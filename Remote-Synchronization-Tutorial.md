> **DO NOT EDIT THIS PAGE**: This page is under heavy active
> development.

## Introduction

The [[Quick Start (om.next)]] introduces Om Next
fundamentals. [[Components, Identity & Normalization]] covers
intermediate concepts. Both of these are necessary reading before
proceeding.

### HTTP Caching

Neither Relay nor Falcor currently make any attempt to solve the HTTP
caching problem. While this may be fine when operating at scale with a
large pool of performance experts to draw from, smaller teams must be
able leverage standard performances strategies. HTTP caching is one of
the most tried and true techniques for enhancing web application
performance and Om Next supports it out of the box.

### Remotes

Om Next parsing works in two modes. The first which we've already seen
takes **query expressions** and turns them into a data tree ready to
be fed into component props. However we haven't yet demonstrate that
Om Next *also* supports a parsing mode to derive new **query
expressions** that cannot be resolved on the client. This feature
enables transparent synchronization with a remote service. We'll see
this synchronization component in detail later, but first we'll examine how
this architecture permits us to recover HTTP caching.

At this point we assume you are now comfortable with Figwheel
configuration and will not cover setup.

## Message Forwarding

> *The big idea is "messaging" - Alan Kay*

Imagine we are designing a live dashboard. This live dashboard will
attract a large number of users. Most of these users will simply read
the stream and will not interact with it. For this reason we would
like to serve these users with a cached response. In a traditional
application we could imagine serving these users via a JSON payload
from the following URL:

```
/dashboard/items
```

If a user is logged in, after rendering the unadorned dashboard we may
make a second request for the users dynamic modifications with
a different end point:

```
/dashboard/user/id/favorites
```

We would then modify the UI to reflect this merged view.

In Om Next of course we represent the query as a recursive data
structure not a simple URL. How can we recover the benefits of HTTP
caching?

As it turns out we can easily filter out the **static** part of the
message from the **dynamic** part of the message and also make two
requests. The **static** part of the message can be trivially hashed.

Let's see how! We'll be using the same data as
[[Queries With Unions]].

### Remotes

Our code looks more or the less the same as before. In this part of
the tutorial we're not at all concerned with what the UI looks like so
we're not providing those parts:

```clj
(ns om-tutorial.core
  (:require [goog.dom :as gdom]
            [goog.crypt :as gcrypt]
            [cognitect.transit :as t]
            [om.next :as om :refer-macros [defui]]
            [om.dom :as dom]
            [cljs.pprint :as pprint])
  (:import [goog.crypt Sha256]))

(enable-console-print!)

(def init-data
  {:dashboard/items
   [{:id 0 :type :dashboard/post
     :author "Laura Smith"
     :title "A Post!"
     :content "Lorem ipsum dolor sit amet, quem atomorum te quo"}
    {:id 1 :type :dashboard/photo
     :title "A Photo!"
     :image "photo.jpg"
     :caption "Lorem ipsum"}
    {:id 2 :type :dashboard/post
     :author "Jim Jacobs"
     :title "Another Post!"
     :content "Lorem ipsum dolor sit amet, quem atomorum te quo"}
    {:id 3 :type :dashboard/graphic
     :title "Charts and Stufff!"
     :image "chart.jpg"}
    {:id 4 :type :dashboard/post
     :author "May Fields"
     :title "Yet Another Post!"
     :content "Lorem ipsum dolor sit amet, quem atomorum te quo"}]})

(defui Post
  static om/IQuery
  (query [this]
    [:id :type :title :author :content]))

(defui Photo
  static om/IQuery
  (query [this]
    [:id :type :title :image :caption]))

(defui Graphic
  static om/IQuery
  (query [this]
    [:id :type :image]))

(defui DashboardItem
  static om/Ident
  (ident [this {:keys [id type]}]
    [type id])
  static om/IQuery
  (query [this]
    (zipmap
      [:dashboard/post :dashboard/photo :dashboard/graphic]
      (map #(conj % :favorites)
        [(om/get-query Post)
         (om/get-query Photo)
         (om/get-query Graphic)]))))

(defui Dashboard
  static om/IQuery
  (query [this]
    [{:dashboard/items (om/get-query DashboardItem)}]))

(defmulti read om/dispatch)
```

So far so good. Let's take a look at our read method:

```clj
(defmethod read :dashboard/items
  [{:keys [state ast]} k _]
  (let [st @state]
    {:value   (into [] (map #(get-in st %)) (get st k))
     :dynamic (update-in ast [:sel]
                #(-> (for [[k _] %]
                       [[k [:favorites]]])
                  (into {})))
     :static  (update-in ast [:sel]
                #(-> (for [[k v] %]
                       [k (into [] (remove #{:favorites}) v)])
                  (into {})))}))
```

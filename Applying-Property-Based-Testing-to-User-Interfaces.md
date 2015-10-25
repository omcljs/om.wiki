## Introduction

Traditional user interface development methodologies present
incredible challenges for automated testing. Mutable object graphs
coupled to mutable view graphs coupled to unmanaged programmatic
mutation are a never-ending seige upon test automation. As a result it
is not uncommon that Quality Assurance (QA) teams must enumerate limited
paths into a vast large state space they cannot hope to cover. It
should thus come as little surprise that end users encounter so many
*simple* bugs in their interactions.

The sad state of affairs is further exacerbated when a product must
target multiple platforms. Automated UI testing frameworks between
platforms vary in their capability (and certainly in their APIs)
requiring an incredible amount of effort duplication. And such testing
frameworks cannot fix the broken foundations and thus still require a
considerable amount of human intervention. This level of human
intervention is rarely something many smaller teams can even afford.

By correcting the foundations we can provide radically enhanced
automated testing of user interfaces.

### Better Foundations

Om Next discourages building user interfaces on quicksand - there are
no mutable objects graphs and there no mutable views. Every state of
the application is a complete and consistent snapshot. Not only that,
React's approach to rendering means that the data should closely
correspond to the shape of the UI. This correspondence is further
strengthened in whne embracing a component co-located query model -
the UI data tree must precisely match the component tree. Not only
that the mutation model is completely managed - it is simple to
fabricate a series of mutation expressions to test some invariant.

*This means we have something to test state transitions again without
rendering at all.*

The implications are enormous for applications that intend to leverage
React Native - *shared* test automation can now cover the web, iOS,
and Android.

As we shall see Om Next is ready for this kind of test auomation
without doing anything more than being constructed of simple good
foundations.

### Property Based Testing

We will see how Om Next's architecture when paired with
[poperty based testing](https://en.wikipedia.org/wiki/QuickCheck) can
ramatically increase our confidence in the correctness of user
interface code with minimal effort. We will use
[test.check](https://github.com/clojure/test.check) a robust and
feature implementation of the property based testing methodology. Even
if you are not familiar with property based testing, the benefits will
become immediately clear.

## Setup

We assume you are now familiar with the previous tutorail setups. We
will not cover that material.

However your `project.clj` should look like the following:

```clj
(defproject om-tutorial "0.1.0-SNAPSHOT"
  :description "FIXME: write description"
  :url "http://example.com/FIXME"
  :license {:name "Eclipse Public License"
            :url "http://www.eclipse.org/legal/epl-v10.html"}
  :dependencies [[org.clojure/clojure "1.7.0"]
                 [org.clojure/clojurescript "1.7.145"]
                 [org.clojure/test.check "0.8.2"]
                 [org.omcljs/om "1.0.0-alpha9-SNAPSHOT"]
                 [figwheel-sidecar "0.4.0" :scope "provided"]])
```

## Applying Property Based Testing to User Interfaces

We will build the state and state transition model for a simple
application. This simple application has a few concepts, people,
friends, and two friending operations - add and remove.

Your ns form should look like the following:

```clj
(ns om-tutorial.core
  (:require [clojure.test.check :as tc]
            [clojure.test.check.generators :as gen]
            [clojure.test.check.properties :as prop]
            [om.next :as om :refer-macros [defui]]))
```

We import the various bits of `test.check` that we'll need and we only
need `defui` from `om.next`.

```clj
(enable-console-print!)

(def init-data
  {:people [{:id 0 :name "Bob" :friends []}
            {:id 1 :name "Laura" :friends []}
            {:id 2 :name "Mary" :friends []}]})

(defui Friend
  static om/Ident
  (ident [this props]
    [:person/by-id (:id props)])
  static om/IQuery
  (query [this]
    [:id :name]))

(defui Person
  static om/Ident
  (ident [this props]
    [:person/by-id (:id props)])
  static om/IQuery
  (query [this]
    [:id :name {:friends (om/get-query Friend)}]))

(defui People
  static om/IQuery
  (query [this]
    [{:people (om/get-query Person)}]))
```

We declare some simple data and the `defui` bits we'll need to
normalize this information.

```clj
(defmulti read om/dispatch)

(defmethod read :people
  [{:keys [state selector] :as env} key _]
  (let [st @state]
    (println selector)
    {:value (om/denormalize selector (get st key) st)})
```

## Appendix

The entire source code follows:

```clj
(ns ui-check.core
  (:require [goog.dom :as gdom]
            [clojure.test.check :as tc]
            [clojure.test.check.generators :as gen]
            [clojure.test.check.properties :as prop]
            [om.next :as om :refer-macros [defui]]
            [om.dom :as dom]))

(enable-console-print!)

(def init-data
  {:people [{:id 0 :name "Bob" :friends []}
            {:id 1 :name "Laura" :friends []}
            {:id 2 :name "Mary" :friends []}]})

(defui Friend
  static om/Ident
  (ident [this props]
    [:person/by-id (:id props)])
  static om/IQuery
  (query [this]
    [:id :name]))

(defui Person
  static om/Ident
  (ident [this props]
    [:person/by-id (:id props)])
  static om/IQuery
  (query [this]
    [:id :name {:friends (om/get-query Friend)}]))

(defui People
  static om/IQuery
  (query [this]
    [{:people (om/get-query Person)}]))

(defmulti read om/dispatch)

(defmethod read :people
  [{:keys [state selector] :as env} key _]
  (let [st @state]
    (println selector)
    {:value (om/denormalize selector (get st key) st)}))

(defmulti mutate om/dispatch)

(defn add-friend [state id friend]
  (letfn [(add* [friends ref]
            (cond-> friends
              (not (some #{ref} friends)) (conj ref)))]
    (if-not (= id friend)
      (-> state
        (update-in [:person/by-id id :friends]
          add* [:person/by-id friend])
        (update-in [:person/by-id friend :friends]
          add* [:person/by-id id]))
      friend)))

(defmethod mutate 'friend/add
  [{:keys [state] :as env} key {:keys [id friend] :as params}]
  {:action
   (fn [] (swap! state add-friend id friend))})

(defn remove-friend [state id friend]
  (letfn [(remove* [friends ref]
            (cond->> friends
              (some #{ref} friends) (into [] (remove #{ref}))))]
    (if-not (= id friend)
      (-> state
        (update-in [:person/by-id id :friends]
          remove* [:person/by-id friend])
        (update-in [:person/by-id friend :friends]
          remove* [:person/by-id id]))
      state)))

(defmethod mutate 'friend/remove
  [{:keys [state] :as env} key {:keys [id friend] :as params}]
  {:action (fn [] (swap! state remove-friend id friend))})

(def app-state
  (atom (om/normalize People init-data true)))

(def parser (om/parser {:read read :mutate mutate}))

(def gen-tx-add-remove
  (gen/vector
    (gen/fmap seq
      (gen/tuple
        (gen/elements '[friend/add friend/remove])
        (gen/fmap (fn [[n m]] {:id n :friend m})
          (gen/tuple
            (gen/elements [0 1 2])
            (gen/elements [0 1 2])))))))

(defn self-friended? [{:keys [id friends]}]
  (boolean (some #{id} (map :id friends))))

(defn prop-no-self-friending []
  (prop/for-all [tx gen-tx-add-remove]
    (let [parser (om/parser {:read read :mutate mutate})
          state  (atom (om/normalize People init-data true))]
      (parser {:state state} tx)
      (let [ui (parser {:state state} (om/get-query People))]
        (not (some self-friended? (:people ui)))))))

(defn friends-consistent? [people]
  (let [indexed (zipmap (map :id people) people)]
    (letfn [(consistent? [[id {:keys [friends]}]]
              (let [xs (map (comp :friends indexed :id) friends)]
                (every? #(some #{id} (map :id %)) xs)))]
      (every? consistent? indexed))))

(defn prop-friend-consistency []
  (prop/for-all [tx gen-tx-add-remove]
    (let [parser (om/parser {:read read :mutate mutate})
          state  (atom (om/normalize People init-data true))]
      (parser {:state state} tx)
      (let [ui (parser {:state state} (om/get-query People))]
        (friends-consistent? (:people ui))))))
```

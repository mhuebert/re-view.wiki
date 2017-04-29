ClojureScript advanced compilation has a hard time handling the names of custom methods on a view. You need to use the super-alpha https://clojurescript.org/guides/externs#externs-inference[Externs Inference] to give a hint to the compiler that your component (eg. `this`) is a `React.Component`. Here's what that looks like:
 
```clj
(defview super-component 
  {:random-color (fn [this]
                   ;; returns color of your face if you screw up externs inference
                   (rand-nth ["blue" "black" "green"]))}
  [^js/React.Component this]
  [:div {:style {:color (.randomColor this)}}])
  
``` 
 
See how we added a hint in the arguments list for `this`, in the function where we call the method. To use externs inference you also need to use the latest ClojureScript alpha and follow the https://clojurescript.org/guides/externs#externs-inference[guide]. 
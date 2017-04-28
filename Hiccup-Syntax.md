_Learn how to write hiccup, to create [React](https://facebook.github.io/react/) elements using [re-view](https://github.com/mhuebert/re-view). (The [original](https://github.com/weavejester/hiccup) Hiccup was for generating HTML directly._)

## Get started with hiccup!

Create a div.

```clj
[:div]
```

Add the class 'red'.
```clj
[:div.red]
```

Add the ID 'my-app'.
```clj
[:div#my-app.red]
```

Add an inline style. Set the font size to be 14.
```clj
[:div#my-app.red {:style {:font-size 14}]}
```

Create an empty text input element.
```clj
[:input {:type "text}]
```

Make the input a [controlled component](https://facebook.github.io/react/docs/forms.html#controlled-components) by specifying a value.

```clj
[:input {:type "text" 
         :value "Hello"}]
```

You'll want to change the value, so specify an `onChange` callback. **hint:** in Hiccup we use dashes instead of camelCase.

```clj
[:input {:type "text" 
         :value "Hello"
         :on-change (fn [e] ...)}]
```

Put a label above the input. Connect the `:input` and `:label` by using `:id` and `:for` attributes.

```clj
[:label {:for "greeting"} "Please enter a greeting."]
[:input#greeting {:type "text" 
                  :value "Hello"
                  :on-change (fn [e] ...)}]
```

Create a paragraph with a sentence of text which includes a link to Apple's website. The link should have an `:href` attribute.

```clj
[:p 
  "Why are you advertising for " [:a {:href "https://www.apple.com"} "Apple?"] ]
```

**Using custom React components**

To use components that you have defined yourself or imported from a library, call the view function directly:

```clj
[:div (my-view-function {:label "Hello, world"})]
```

You can include any React component, not just those created with Re-View.

Now you know basic hiccup!

### Extras

*Working with classes*

Add a class to an element with the `:class` attribute.

```clj
[:div {:class "red"}]
```

Add a vector of classes with the `:classes` attribute.

```clj
[:div {:classes ["red" "big-border"]}]
```

It's okay to combine `:class`, `:classes` and additional classes on the element name.

```clj
[:div.text-center {:classes ["red" "big-border"]
                   :class "text-shadow"}]
```

It's okay for an item in the `:classes` vector to be nil. Use this for conditional classes.

```clj
[:div {:classes ["red" (when active? "big-border")]}]
```

*including lists*

You can include a list or sequence in the body of an element. 

This:
```clj
[:div (for [n [1 2 3]]
        [:span n]))]
```

Is equivalent to:
```clj
[:div [:span 1] [:span 2] [:span 3]]
```

This only works for Clojure seqs and lists, *not* for vectors or sets.
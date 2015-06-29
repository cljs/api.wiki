Some thoughts:

- We want readers to quickly get at the essence of how to use the symbol.
- Examples should be simple.

## License

All examples are licensed as CC0, same as clojuredocs and grimoire.

### Style

Here are some styling rules for keeping docs consistent:

```clj
(expression)
;;=> result

(invalid-expression)
;; ERROR: message

(invalid-expression)
;; WARNING: message

(printing-expression)
;; Prints:
;; line1
;; line2
;;=> result
```

Don't show the result of an expression unless you think it's important.  For example, `(def a 12)` return 12, but we don't show it.

```clj
(def a 12)
a
;;=> 12
```

### Interspersing Text

Since examples are markdown-formatted, you can intersperse text.

    ```
    (assoc {} :foo "bar")
    ;;=> {:foo "bar"}
    ```
    
    Some text to explain another usage:

    ```
    (assoc {} :a "b" :c "d)
    ;;=> {:a "b" :c "d"}
    ```

No set rules for when to do this yet, but we prefer this
over writing long comments in code blocks.

### Example Template with Unique ID

Examples are uniquely identified by a 6 digit hash:

__[>> Example template with random ID generator](http://cljsinfo.github.io/cljs-api-docs/example-template.html)__

    ===== Example#387a62
    
    ```
    (markdown code block.  write code here!)
    ```


### Separate Examples

A single example section can have multiple example expressions, of course.
But we can also include multiple sections.

    ===== Example#a46c8f
    
    ```
    (conj [] "foo")
    ;;=> ["foo"]

    (apply conj [] "foo" "bar")
    ;;=> ["foo" "bar"]
    ```

    some text here, and then another code block

    ```
    (conj #{} "foo")
    ;;=> #{"foo"}
    ```

    ===== Example#bfd2a4
    
    ```
    more advanced example here?
    ```

No set rules for choosing when to separate examples into different sections
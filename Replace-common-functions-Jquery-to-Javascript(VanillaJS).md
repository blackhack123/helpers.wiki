## Replace common functions Jquery to Javascript(VanillaJS)

Hi i'm going to try how is very easy replace the jquery to Javascript :

**Selectors**

    $("body") => document.body
    $("html") => document.documentElement
    $(selector) => document.querySelector(selector)
    $elem.find(selector) => elem.querySelector(selector)
    $elem.parent() => elem.parentNode
    $elem.closest('.country') => elem.closest('.country'`
    $input.closest('form') => input.form
    siblings: $el.prev() and $el.next() => el.previousElementSibling and el.nextElementSibling



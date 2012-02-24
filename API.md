Use `.forcesRelevant( 'relevant', boolean )` to toggle relevance. This will check if elements in the matched set are changing state, and if they are, fire the appropriate [event](Events).

In most cases, you will not need to use `.forcesRelevant( 'show' )` or `.forcesRelevant( 'hide' )`. There is a default event listener bound to `document` that will invoke show and hide based on relevant/irrelevant events. However, you will need to intercept these events if you wish to show/hide a parent or ancestor element. See [forms example](Forms example).


## .forcesRelevance( 'relevant', true )

indicates an element should be made relevant (shown). No change for relevant elements, irrelevant elements will trigger a `relevant` event.

## .forcesRelevance( 'relevant', false )

indicates an element should be made irrelevant (hidden). No change for irrelevant elements, relevant elements will trigger an `irrelevant` event.

## .forcesRelevance( 'show' )

1. enables descendent form elements and self
2. removes `@hidden` attribute
3. removes `aria-hidden`
4. shows the element (uses a `slideDown` transition)
5. fires event `relevant-done`

## .forcesRelevance( 'hide' )

1. hides element (no animation, hiding is immediate)
2. disables descendent form fields and self (if a form field)
3. adds `@hidden` attribute
4. adds `aria-hidden`
5. fires event `irrelevant-done`
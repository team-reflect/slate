# Accessibility

Slate is designed to be accessible for users with disabilities, including those using assistive technologies like screen readers and keyboard-only navigation. This guide covers best practices for building accessible editors with Slate, aligned with WCAG 2.2 (AA) standards.

## Overview

The `<Editable>` component includes built-in accessibility features:
- Semantic `role="textbox"` for proper identification
- Full keyboard navigation support (arrow keys, Shift+arrow for selection, etc.)
- Screen reader announcements for content changes
- Support for standard ARIA attributes

## Basic Accessibility Setup

To create an accessible Slate editor, you must provide proper labeling:

```jsx
import { Slate, Editable, withReact } from 'slate-react'
import { createEditor } from 'slate'

const editor = withReact(createEditor())

export function AccessibleEditor() {
  const [value, setValue] = useState([
    { type: 'paragraph', children: [{ text: '' }] }
  ])

  return (
    <Slate editor={editor} value={value} onChange={setValue}>
      <Editable
        // Provide a descriptive label
        aria-label="Document editor"
        // Or link to a label element
        aria-labelledby="editor-label"
        // Provide hints or requirements
        aria-describedby="editor-hint"
        placeholder="Start typing..."
      />
      <div id="editor-hint" hidden>
        Use formatting toolbar buttons or keyboard shortcuts to style text.
      </div>
    </Slate>
  )
}
```

## ARIA Attributes

### aria-label

Provides an accessible name for the editor when there's no associated label element:

```jsx
<Editable aria-label="Email body editor" />
```

### aria-labelledby

References a label element by ID:

```jsx
<label id="editor-label">Document Title:</label>
<Editable aria-labelledby="editor-label" />
```

Note: This is preferred over `aria-label` when a visible label exists.

### aria-describedby

Provides additional description for help text, requirements, or error messages:

```jsx
<Editable
  aria-describedby="requirements error-message"
/>
<div id="requirements">Maximum 5000 characters</div>
<div id="error-message" role="alert">
  This field is required
</div>
```

### aria-multiline

Always set to `true` by default (since Slate editors can contain multiple lines):

```jsx
<Editable aria-multiline={true} />
```

### aria-disabled

Automatically set to `true` when the editor is in read-only mode:

```jsx
<Editable readOnly={true} />
{/* aria-disabled="true" is automatically applied */}
```

## Labeling and Error Handling

Strong labeling is essential for accessibility:

```jsx
export function FormField() {
  const [value, setValue] = useState([...])
  const [error, setError] = useState(null)

  const handleChange = (newValue) => {
    setValue(newValue)
    setError(null) // Clear error on change
  }

  const editorId = 'bio-editor'
  const errorId = error ? 'bio-error' : undefined

  return (
    <div>
      <label htmlFor={editorId}>
        Biography
        <span aria-label="required">*</span>
      </label>
      <Slate editor={editor} value={value} onChange={handleChange}>
        <Editable
          id={editorId}
          aria-describedby={errorId}
          aria-invalid={!!error}
          placeholder="Tell us about yourself..."
        />
      </Slate>
      {error && (
        <div id={errorId} role="alert">
          {error}
        </div>
      )}
    </div>
  )
}
```

## Keyboard Navigation

Slate supports standard keyboard shortcuts for navigating and editing text:

- **Arrow Keys** - Move cursor left/right/up/down
- **Shift + Arrow** - Extend selection
- **Ctrl/Cmd + Arrow** - Move by word
- **Ctrl/Cmd + Z** - Undo
- **Ctrl/Cmd + Shift + Z / Ctrl + Y** - Redo
- **Backspace / Delete** - Delete characters
- **Ctrl/Cmd + Backspace** - Delete word

No additional keyboard setup is required - these work out of the box.

### Custom Keyboard Shortcuts

When implementing custom keyboard shortcuts, ensure they don't conflict with accessibility helpers:

```jsx
import { Hotkeys } from 'slate-react'

export function EditorWithCustomShortcuts() {
  const handleKeyDown = (event) => {
    // Don't intercept standard accessibility shortcuts
    if (Hotkeys.isUndo(event) || Hotkeys.isRedo(event)) {
      return // Let Slate handle it
    }

    if (event.ctrlKey && event.key === 't') {
      event.preventDefault()
      // Apply custom formatting...
    }
  }

  return (
    <Slate editor={editor} value={value} onChange={setValue}>
      <Editable
        onKeyDown={handleKeyDown}
        aria-label="Rich text editor with custom shortcuts"
      />
    </Slate>
  )
}
```

## Semantic HTML

Use semantic HTML in your custom element and leaf renderers:

### ✓ Good - Semantic HTML

```jsx
export function renderElement(props) {
  const { element, children, attributes } = props

  switch (element.type) {
    case 'heading':
      return <h2 {...attributes}>{children}</h2>
    case 'paragraph':
      return <p {...attributes}>{children}</p>
    case 'list-item':
      return <li {...attributes}>{children}</li>
    case 'quote':
      return <blockquote {...attributes}>{children}</blockquote>
    default:
      return <p {...attributes}>{children}</p>
  }
}
```

### ✗ Bad - Generic elements

```jsx
export function renderElement(props) {
  const { element, children, attributes } = props
  // Using only divs loses semantic meaning
  return <div {...attributes}>{children}</div>
}
```

## Focus Management

Focus should be managed predictably:

```jsx
export function Editor() {
  const editorRef = useRef(null)

  // Focus the editor on mount
  useEffect(() => {
    if (editorRef.current) {
      editorRef.current.focus()
    }
  }, [])

  return (
    <Slate editor={editor} value={value} onChange={setValue}>
      <Editable
        ref={editorRef}
        aria-label="Editor content"
      />
    </Slate>
  )
}
```

## Live Regions

Announce important changes to screen reader users using `aria-live`:

```jsx
export function EditorWithAnnouncements() {
  const [status, setStatus] = useState('')

  const handleSave = async () => {
    try {
      setStatus('Saving...') // Screen readers announce this
      await saveContent(value)
      setStatus('Content saved successfully')
      setTimeout(() => setStatus(''), 3000)
    } catch (error) {
      setStatus(`Error: ${error.message}`)
    }
  }

  return (
    <>
      <div aria-live="polite" aria-atomic="true">
        {status}
      </div>
      <Slate editor={editor} value={value} onChange={setValue}>
        <Editable aria-label="Document content" />
      </Slate>
      <button onClick={handleSave}>Save</button>
    </>
  )
}
```

## Toolbar Accessibility

If providing a formatting toolbar:

```jsx
export function EditorWithToolbar() {
  const handleBold = () => {
    Editor.addMark(editor, 'bold', true)
  }

  return (
    <div>
      <div
        role="toolbar"
        aria-label="Text formatting options"
        style={{ display: 'flex', gap: '8px' }}
      >
        <button
          onMouseDown={(e) => {
            e.preventDefault()
            handleBold()
          }}
          aria-pressed={isBoldActive}
          title="Bold (Ctrl+B)"
        >
          <strong>B</strong>
        </button>
        {/* More formatting buttons... */}
      </div>
      <Slate editor={editor} value={value} onChange={setValue}>
        <Editable aria-label="Document content" />
      </Slate>
    </div>
  )
}
```

## Testing for Accessibility

### Screen Reader Testing

Test with real screen readers:
- **macOS/iOS**: VoiceOver (built-in)
- **Windows**: NVDA (free) or JAWS (commercial)
- **Linux**: Orca

Key things to verify:
- Editor is labeled properly
- Content changes are announced
- Keyboard navigation works as expected

### Keyboard Navigation Testing

Test with keyboard only (no mouse):
- Tab into the editor
- Navigate and select content with arrow keys
- Use standard shortcuts (Ctrl+Z, Ctrl+B, etc.)
- Verify toolbar is accessible with Tab key

### Automated Testing

Run accessibility audits:

```jsx
import { axe, toHaveNoViolations } from 'jest-axe'

describe('Editor Accessibility', () => {
  test('should not have accessibility violations', async () => {
    const { container } = render(
      <Editor aria-label="Test editor" />
    )
    const results = await axe(container)
    expect(results).toHaveNoViolations()
  })
})
```

## Common Accessibility Issues

### ✗ Missing Labels

```jsx
// BAD - Editor not labeled
<Slate editor={editor} value={value} onChange={setValue}>
  <Editable />
</Slate>
```

Screen readers won't know what the editor is for. Use `aria-label` or `aria-labelledby`.

### ✗ Non-Semantic Elements

```jsx
// BAD - Using div for headings
export const renderElement = ({ children, attributes }) => {
  if (element.type === 'heading') {
    return <div {...attributes}>{children}</div>
  }
}
```

Use semantic HTML like `<h1>`, `<h2>`, etc.

### ✗ Keyboard Shortcuts That Conflict

```jsx
// BAD - Intercepting Tab without handling it properly
onKeyDown={(event) => {
  if (event.key === 'Tab') {
    event.preventDefault()
    // ... custom behavior without proper fallback
  }
}}
```

Ensure custom keyboard handling doesn't break accessibility. Tab should move focus between focusable elements.

### ✗ Hidden Content Still Focusable

```jsx
// BAD - Hidden but still in tab order
<div style={{ display: 'none' }}>
  <button>Delete</button>
</div>
```

Either use `hidden` attribute or ensure display: none removes from tab order (it should, but verify).

## Autocomplete and Mentions

When implementing autocomplete or mentions features, follow the ARIA combobox/listbox pattern:

```jsx
const [selectedIndex, setSelectedIndex] = useState(0)
const [showSuggestions, setShowSuggestions] = useState(false)
const mentionsListId = 'mentions-list'
const selectedItemId = `mentions-item-${selectedIndex}`

return (
  <>
    <Editable
      aria-label="Editor with mentions"
      aria-haspopup="listbox"
      aria-expanded={showSuggestions}
      aria-controls={showSuggestions ? mentionsListId : undefined}
      aria-activedescendant={showSuggestions ? selectedItemId : undefined}
      onKeyDown={(event) => {
        if (showSuggestions) {
          switch (event.key) {
            case 'ArrowDown':
              event.preventDefault()
              setSelectedIndex(prev => (prev + 1) % suggestions.length)
              break
            case 'ArrowUp':
              event.preventDefault()
              setSelectedIndex(prev => 
                prev === 0 ? suggestions.length - 1 : prev - 1
              )
              break
            case 'Enter':
            case 'Tab':
              event.preventDefault()
              insertSuggestion(suggestions[selectedIndex])
              setShowSuggestions(false)
              break
            case 'Escape':
              event.preventDefault()
              setShowSuggestions(false)
              break
          }
        }
      }}
    />
    
    {showSuggestions && suggestions.length > 0 && (
      <div
        id={mentionsListId}
        role="listbox"
        aria-label="Suggestion options"
      >
        {suggestions.map((item, i) => (
          <div
            id={`mentions-item-${i}`}
            key={item.id}
            role="option"
            aria-selected={i === selectedIndex}
            onClick={() => {
              insertSuggestion(item)
              setShowSuggestions(false)
            }}
          >
            {item.label}
          </div>
        ))}
      </div>
    )}
  </>
)
```

### Key ARIA Attributes for Mentions/Autocomplete:

- **`aria-haspopup="listbox"`** - Indicates the editor can open a listbox of suggestions
- **`aria-expanded={boolean}`** - Tracks if the suggestion list is visible
- **`aria-controls`** - Links the editor to the listbox it controls
- **`aria-activedescendant`** - Announces which item is currently highlighted
- **`role="listbox"`** - Container for suggestions
- **`role="option"`** - Individual suggestion items
- **`aria-selected`** - Indicates which option is currently selected

### Why This Matters

Without these ARIA attributes:
- ❌ Screen readers won't announce which suggestion is selected
- ❌ Users won't know when the suggestion list opens/closes
- ❌ Arrow key navigation won't be properly announced
- ❌ Keyboard focus won't be properly managed

With ARIA:
- ✅ Screen readers announce "Suggestion options, 5 items" when opened
- ✅ Users hear "Mention Bob, option 1 of 5" as they navigate
- ✅ Selection changes are announced in real-time
- ✅ Full keyboard control is semantically clear

## WCAG 2.2 (AA) Compliance

Slate's accessibility features help meet WCAG guidelines:

- **1.3.1 Info and Relationships** - Use semantic HTML for structure
- **2.1.1 Keyboard** - Full keyboard navigation supported
- **2.1.2 No Keyboard Trap** - Users can tab freely
- **2.4.3 Focus Order** - Focus follows logical reading order
- **2.4.7 Focus Visible** - Browser handles focus indicator
- **3.2.2 On Input** - Editors don't have unexpected behavior on input
- **3.3.2 Labels** - Provide aria-label or aria-labelledby
- **4.1.2 Role, State, Properties** - ARIA attributes properly set

## Additional Resources

- [WAI ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [WCAG 2.2 Guidelines](https://www.w3.org/WAI/WCAG22/quickref/)
- [MDN Web Docs - Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [WebAIM - Contenteditable](https://webaim.org/techniques/contenteditable/)

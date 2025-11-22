## 1. Concept
The library implements an **HTML/CSS-like approach** to building user interfaces within the Raylib/C# environment.
A key architectural feature is the rejection of classic OOP widget inheritance (there are no specific `Button`, `Input`, or `Panel` classes). Instead, the library utilizes the **Composition over Inheritance** pattern:
*   **Visuals:** Constructed using a single generic class, `UIElement`, which behaves similarly to an HTML `<div>`.
*   **Logic:** Behavior (clicks, drag-and-drop, effects) is attached via composable modules called **Manipulators**.

This approach offers high flexibility: any element can function as a button, a container, or a text input field without altering the class inheritance hierarchy.

## 2. Layout Engine
Instead of primitive absolute positioning, a custom **Flexbox engine** has been implemented.
It supports properties analogous to CSS Flexbox:
*   **Display:** `display: flex` / `block` / `none`
*   **Flow Control:** `flex-direction`, `flex-wrap`
*   **Alignment:** `justify-content`, `align-items`, `align-content`, `align-self`
*   **Flexible Sizing:** `flex-grow`, `flex-shrink`, `flex-basis`
*   **Standard Box Model:** `margin`, `padding`, `border`, `box-sizing` (content-box/border-box)

Additionally, `position: absolute/fixed/relative` is supported for out-of-flow positioning.

## 3. Styling and Selectors
Styling is completely decoupled from logic and tree construction. A CSS-like engine (`StyleComputer`) is implemented, supporting:
*   **Cascading and Inheritance:** Properties (e.g., `font-size`, `color`) are inherited from parent elements.
*   **Selectors:** Supports selectors by ID (`#id`), classes (`.class`), class combinations, and state pseudo-classes (`:hover`, `:active`).
*   **Specificity Calculation:** The engine correctly prioritizes styles based on specificity (ID > Class > Tag) and handles `inline-styles`.

**C# Style Definition Example:**
```csharp
// Example from StyleSheet.cs
_default.Rules.Add(new StyleRule(new Selector(".menu-item:hover .dropdown-panel"))
{
    Properties =
    {
        [s.display] = s.display_flex, // Show element when hovering over parent
        [s.background_color] = "white"
    }
});
```

## 4. Rendering and Z-Index
The renderer implements the concept of **Stacking Contexts**. This ensures that elements with `z-index` and specific positioning (`absolute`/`fixed`) are rendered in the correct order above other elements, regardless of their sequence in the `Children` array.

## 5. Interactivity (Manipulators)
Any `UIElement` can handle user input by implementing the `IManipulator` interface.
Events are processed centrally via the `UIManager`, which accounts for element overlap (Hit Testing respects `z-index`).

```csharp
public interface IManipulator
{
    void OnMouseEnter();
    void OnMouseLeave();
    void OnMouseDown();
    void OnMouseUp();
    void OnClick();
}
```
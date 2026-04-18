## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Unlabeled Nested Buttons]
**Learning:** WPF Buttons containing emojis or complex nested layouts (like `StackPanel` containing an icon and text) are not reliably interpreted by all screen readers. The screen reader might read "Button" or try to read the child elements individually out of context.
**Action:** Always add `AutomationProperties.Name` to buttons containing emojis or complex layouts to provide a clear, unified label for screen readers.

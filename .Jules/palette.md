## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Screen readers often struggle with WPF Buttons that contain non-text elements (like emojis) directly in their `Content` or that contain nested complex layouts (like a `StackPanel` grouping an icon `Path` and a `TextBlock`). In these cases, the screen reader may either read the emoji literally or just announce "Button" without aggregating the nested text properly.
**Action:** Always add `AutomationProperties.Name` to the parent `Button` control whenever its content includes emojis or complex nested layouts to ensure a clear, concise announcement for screen reader users.

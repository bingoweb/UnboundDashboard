## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** WPF buttons with nested complex layouts (like `StackPanel` containing paths and text) or content containing emojis may not be announced correctly or clearly by screen readers.
**Action:** Always add `AutomationProperties.Name` to buttons with nested complex layouts or emojis to ensure screen readers provide a clear and concise description of the button's action.

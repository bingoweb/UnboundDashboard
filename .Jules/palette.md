## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons]
**Learning:** Buttons with nested complex layouts (like StackPanels) or emojis can cause screen readers to announce confusing content. They need explicit naming.
**Action:** Always add AutomationProperties.Name to buttons containing nested layouts or emojis to ensure clear screen reader behavior.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Buttons with Emojis and Complex Layouts]
**Learning:** Buttons containing complex nested layouts (like a `StackPanel` with an icon `Path` and a `TextBlock`) or emojis can cause screen readers to announce confusing visual structures or emoji descriptions instead of clear, actionable text.
**Action:** Always define `AutomationProperties.Name` on the parent `<Button>` control for buttons with complex content or emojis. The value should be a clean, text-only string representing the button's action.

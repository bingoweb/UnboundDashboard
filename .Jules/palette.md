## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Screen Readers with Complex Button Content]
**Learning:** Screen readers reading WPF buttons containing complex UI (e.g., `StackPanel` containing icons and text) or text starting with emojis will not always announce them clearly or might announce the internal types ("StackPanel", or the emoji descriptor).
**Action:** Always add `AutomationProperties.Name` to buttons that don't just have simple text content, particularly if they include icons, `StackPanel`s, or emojis, to explicitly dictate what the screen reader should announce.

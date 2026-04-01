## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-04-01 - [WPF Accessibility: Unlabeled Complex Buttons]
**Learning:** WPF buttons that contain complex nested layouts (e.g., a `StackPanel` containing a `Path` icon and a `TextBlock`) or emojis are not always reliably announced by screen readers, particularly if the text is deeply nested or obscured by the visual structure.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `<Button>` element for buttons containing emojis or complex nested child layouts to ensure a clean, accurate screen reader announcement.

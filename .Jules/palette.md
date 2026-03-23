## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Screen readers struggle to automatically announce meaningful names for buttons that contain nested layouts (like `StackPanel` containing an icon and a `TextBlock`) or buttons where the `Content` property includes emojis.
**Action:** Always add explicit `AutomationProperties.Name` to buttons with complex internal layouts or emojis in their content to ensure proper screen reader announcement.

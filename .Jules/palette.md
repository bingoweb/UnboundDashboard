## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Complex Content in Buttons]
**Learning:** Screen readers struggle to parse WPF Buttons that use standard `Content` containing emojis (e.g., `🔍 Bağlantıyı Test Et`) or complex nested layouts (e.g., a `StackPanel` containing an icon and a `TextBlock`). In these cases, the screen reader may either announce the raw emoji names or fail to accurately convey the primary action text.
**Action:** Always add `AutomationProperties.Name` to any Button containing an emoji or a complex nested layout. Make sure the property value contains only plain text corresponding to the action (e.g., `AutomationProperties.Name="Bağlantıyı Test Et"`).

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Complex Buttons]
**Learning:** Screen readers can struggle or read unwanted Unicode descriptions for buttons containing emojis (e.g., "⚡ Kaydet ve Bağlan") and might not properly announce the content of buttons that use nested complex layouts (like a `StackPanel` containing an icon and a `TextBlock`).
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `<Button>` control for buttons containing emojis or complex nested layouts to ensure clean, text-only screen reader announcements.

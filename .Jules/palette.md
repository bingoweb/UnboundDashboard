## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Screen readers announce emojis embedded in text (like "🔍 Bağlantıyı Test Et") and struggle with buttons containing complex nested layouts (like `StackPanel` with icons and text).
**Action:** Always add `AutomationProperties.Name` with clean, text-only values to buttons containing emojis or complex layouts to ensure proper screen reader announcement.

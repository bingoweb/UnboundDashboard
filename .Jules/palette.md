## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2025-02-12 - [WPF Accessibility: Complex Layout & Emoji Buttons]
**Learning:** Screen readers may not clearly announce buttons that have complex nested layouts (like `StackPanel` containing paths and text blocks) or buttons that contain emojis in their text content.
**Action:** Always add `AutomationProperties.Name` to buttons that use complex layouts or contain emojis to ensure proper and clean screen reader announcement.

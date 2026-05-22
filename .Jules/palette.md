## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Complex Button Layouts]
**Learning:** WPF buttons that contain emojis or complex nested layouts (like a StackPanel containing an Icon and a TextBlock) are poorly handled by screen readers, often reading the text confusingly or trying to read out the icon paths/emojis.
**Action:** Always add an explicit, emoji-free `AutomationProperties.Name` on the parent `<Button>` control to ensure a clean, text-only announcement.

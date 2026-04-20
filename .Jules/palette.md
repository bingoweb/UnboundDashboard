## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-04-20 - [WPF Accessibility: Complex Layout Buttons]
**Learning:** Screen readers may not correctly read buttons with nested complex layouts (like an icon in a StackPanel with a TextBlock) or buttons containing emojis (like "🔍 Bağlantıyı Test Et").
**Action:** Always add `AutomationProperties.Name` to buttons with complex layouts or emojis to ensure they are read out cleanly and correctly by screen readers.

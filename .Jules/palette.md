## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Layout Buttons]
**Learning:** WPF Buttons containing complex nested layouts (like a StackPanel with an Icon/Path and a TextBlock) or emojis may not be properly announced by screen readers, causing confusing or overly verbose readings.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `<Button>` control when using nested layouts or emojis, ensuring screen readers announce clean, text-only descriptions.

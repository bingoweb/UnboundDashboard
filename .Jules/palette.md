## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons]
**Learning:** Buttons with nested complex layouts (e.g., a StackPanel containing an icon and a TextBlock) or buttons containing emojis cause screen readers to stutter or read raw XAML structures.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `<Button>` control to ensure proper, clean text-only screen reader announcement. Omit any emojis from the property value.

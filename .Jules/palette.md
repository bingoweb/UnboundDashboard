## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons]
**Learning:** Buttons with complex nested layouts (like StackPanel with an icon and text) or those containing emojis require explicit text-only `AutomationProperties.Name` on the parent control to ensure proper screen reader announcement.
**Action:** Always add `AutomationProperties.Name` to the parent button control in such cases, omitting any emojis.

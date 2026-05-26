## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Screen readers struggle to cleanly announce WPF Buttons that contain complex nested layouts (like StackPanel with an Icon and TextBlock) or buttons that include emojis directly in their Content property.
**Action:** Always add an explicit, text-only `AutomationProperties.Name` to Buttons with nested layouts or emojis to ensure clean and clear announcements.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Layouts and Emoji Contents in Buttons]
**Learning:** Screen readers cannot always cleanly infer a button's name when the button contains complex nested layouts (like a StackPanel containing an icon and text) or when its content contains emojis alongside text. This can result in confusing screen reader output or missing announcements entirely.
**Action:** All XAML input controls, icon-only buttons, buttons with nested complex layouts, and buttons containing emojis must explicitly define `AutomationProperties.Name` on the parent control to ensure proper screen reader announcement. When specifying the name, omit emojis to ensure clean, text-only output.

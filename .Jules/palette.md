## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Nested Layout and Emoji Buttons]
**Learning:** Screen readers may not properly announce buttons that contain complex nested layouts (like a `StackPanel` with an icon and text) or buttons that contain emojis alongside text.
**Action:** Always explicitly define `AutomationProperties.Name` on buttons with nested complex layouts or emojis to ensure screen readers provide clear context.

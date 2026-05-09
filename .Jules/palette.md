## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex & Emoji Buttons]
**Learning:** Screen readers often struggle with WPF buttons that contain complex visual trees (like nested `StackPanel` and `Path` elements) or strings prefixed with emojis. In the former case, they may read out structural element types instead of text; in the latter, they explicitly read emoji descriptions which disrupts clean navigation.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent button control for buttons with complex layouts or containing emojis. When the content includes emojis, omit them from the `AutomationProperties.Name` value to ensure a clean, text-only announcement.

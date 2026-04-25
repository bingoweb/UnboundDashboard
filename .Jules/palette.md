## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-24 - [WPF Accessibility: Complex and Emoji Buttons]
**Learning:** Screen readers may improperly announce buttons that contain complex inner layouts (like StackPanel with multiple elements) or emojis in their content, reducing clarity for visually impaired users.
**Action:** Explicitly define `AutomationProperties.Name` on the parent `Button` control to provide clean, text-only screen reader announcements, specifically targeting buttons with emojis and complex nested layouts.

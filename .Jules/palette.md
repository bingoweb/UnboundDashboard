## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Screen readers struggle to correctly announce buttons that contain complex layouts (like `StackPanel` with icons and text) or standard string content that includes emojis. They may read out unintended details or emoji descriptions that confuse the user.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `Button` control when it contains emojis, icon-only content, or nested complex layouts to ensure proper screen reader announcement.

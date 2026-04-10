## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Buttons with Complex Layouts or Emojis]
**Learning:** Screen readers struggle to parse WPF buttons that contain complex nested layouts (like a StackPanel with an icon Path and a TextBlock) or emojis in their text content. They may announce the button as empty or read emojis incorrectly, reducing accessibility.
**Action:** Always explicitly set `AutomationProperties.Name` on buttons containing emojis or custom nested UI structures (like Icon + Text) to ensure screen readers announce a clear, concise action label.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-24 - [WPF Accessibility: Complex Layout and Emoji Buttons]
**Learning:** WPF Buttons containing nested complex layouts (like `StackPanel` with icons and text) or explicit emojis in their `Content` might not be announced correctly or clearly by screen readers. Screen readers might try to read out the UI tree or pronounce emojis in confusing ways.
**Action:** Always add explicit `AutomationProperties.Name` to buttons that use complex nested content or contain emojis to ensure a clean, accurate announcement.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-05-30 - [WPF Accessibility: Complex Layout and Emoji Buttons]
**Learning:** Buttons with nested complex layouts (like StackPanel) and emoji buttons need explicit names for screen readers, and emojis should be omitted from the property value to ensure clean text-only screen reader announcements.
**Action:** Always add `AutomationProperties.Name` to these buttons without emojis.

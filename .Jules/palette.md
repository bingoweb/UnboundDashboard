## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons & Emoji Content]
**Learning:** Screen readers struggle with complex WPF buttons (e.g., those containing `StackPanel` with icons and text) and can read emojis in confusing ways. Without explicit names, screen readers might dissect the inner layout or read the emoji's internal name instead of the actual intended action.
**Action:** Always add `AutomationProperties.Name` to buttons with complex layouts (like icons alongside text) and buttons that use emojis. Set the property value to clean, text-only strings omitting any emojis to ensure proper screen reader announcement.

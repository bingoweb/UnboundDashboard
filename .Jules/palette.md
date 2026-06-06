## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-06-15 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Buttons with complex layouts (like nested StackPanels with icons) or those containing emojis do not provide clean, text-only announcements for screen readers automatically.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent control (omitting emojis) to ensure proper screen reader announcements.

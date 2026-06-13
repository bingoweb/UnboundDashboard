## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-06-13 - [WPF Accessibility: Complex Layout Buttons]
**Learning:** Buttons containing nested complex layouts (like StackPanels with paths and text) or emojis might not have their text correctly exposed to screen readers in WPF.
**Action:** Always add `AutomationProperties.Name` to these buttons to ensure clean and correct screen reader announcements.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Complex Layout Buttons]
**Learning:** Buttons containing emojis or complex nested layouts (e.g., StackPanels) must explicitly define AutomationProperties.Name (omitting any emojis) on the parent control to ensure clean, text-only screen reader announcements.
**Action:** Always add AutomationProperties.Name without emojis for such buttons.

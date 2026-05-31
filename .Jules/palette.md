## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-05-31 - [WPF Accessibility: Emojis & Complex Buttons]
**Learning:** Buttons with emojis or complex layouts (like nested StackPanels with icons) create noisy or empty screen reader announcements.
**Action:** Always add explicit `AutomationProperties.Name` to these buttons, omitting emojis to ensure clean, text-only announcements.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-06-18 - [WPF Accessibility: Emojis and Complex Buttons]
**Learning:** Buttons containing emojis or complex nested layouts (like StackPanels) must have clean AutomationProperties.Name defined to prevent screen readers from reading raw emojis or struggling to parse nested elements.
**Action:** Explicitly set AutomationProperties.Name with plain text equivalents for these types of buttons.

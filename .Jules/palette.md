## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons & Emojis]
**Learning:** Buttons with complex layouts (like nested StackPanels) or emojis need explicit `AutomationProperties.Name` so screen readers announce clean, meaningful text rather than reading out UI structures or emoji names.
**Action:** Always add `AutomationProperties.Name` (without emojis) to buttons with complex internal structures or emojis.

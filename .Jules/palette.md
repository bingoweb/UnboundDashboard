## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2025-02-12 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Buttons with complex inner layouts (like icons and text in a StackPanel) or emojis need explicit `AutomationProperties.Name` for clean screen reader announcements, avoiding reading out emojis or describing internal elements.
**Action:** Explicitly define `AutomationProperties.Name` on parent controls containing emojis or complex inner layouts.

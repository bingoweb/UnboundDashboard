## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.
## 2026-05-18 - [WPF Accessibility: Complex Buttons]
**Learning:** Buttons with complex layouts (e.g., StackPanel containing icons and text) need `AutomationProperties.Name` explicitly defined on the button itself. Screen readers may struggle to properly announce the button's purpose if they have to navigate through the complex internal structure. Additionally, icon-only buttons need it since they have no inner text. Also, buttons containing emojis should have clean text without emojis in `AutomationProperties.Name` for better screen reader announcements.
**Action:** Always add `AutomationProperties.Name` to buttons with nested layouts (like StackPanels), icon-only buttons, or buttons containing emojis.

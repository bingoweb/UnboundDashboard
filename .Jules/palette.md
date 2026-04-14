## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons]
**Learning:** Screen readers struggle to announce the purpose of buttons that contain complex nested layouts (like StackPanels containing both icons and text) or emoji characters. They may read out the visual structure or the emoji name instead of the button's intended action.
**Action:** Always add `AutomationProperties.Name` to the parent control of buttons with nested layouts or emojis to provide a clear, concise label for screen readers.

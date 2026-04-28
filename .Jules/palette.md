## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Nested Content and Emojis in Buttons]
**Learning:** When WPF buttons contain complex nested layouts (like StackPanels combining icons and text) or string content that starts with emojis, screen readers often fail to announce the button's intended purpose clearly. They might just announce "Button" or read out the unicode for the emoji instead of the text.
**Action:** Always add explicit text-only `AutomationProperties.Name` attributes to buttons with complex internal layouts or emojis to ensure clean and meaningful screen reader announcements.

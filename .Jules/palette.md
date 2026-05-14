## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Screen Readers and Buttons]
**Learning:** Screen readers struggle to announce WPF buttons with complex layouts (like nested StackPanels with TextBlocks/Paths) or buttons where the `Content` property contains emojis. This leads to silent buttons or cluttered announcements (like "magnifying glass glass").
**Action:** Always add an explicit `AutomationProperties.Name` to buttons with nested layouts or buttons whose text includes decorative emojis, ensuring the name is clean text only.

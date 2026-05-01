## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Emojis and Nested Layouts in Buttons]
**Learning:** Screen readers struggle with WPF buttons containing emojis or complex nested layouts (like StackPanels), often reading them poorly or skipping content. Emojis must be excluded from explicit text labels.
**Action:** Always explicitly define `AutomationProperties.Name` on the parent `<Button>` control containing emojis or nested layouts.

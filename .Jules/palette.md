## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons and Emojis]
**Learning:** Screen readers struggle to cleanly announce WPF buttons that contain complex inner layouts (like StackPanels with Paths and TextBlocks) or emojis, often resulting in cluttered or confusing audio feedback.
**Action:** Always explicitly define `AutomationProperties.Name` on buttons containing complex layouts or emojis, ensuring the value contains clean, text-only descriptions.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2025-04-08 - [WPF Accessibility: Unlabeled Complex Buttons]
**Learning:** WPF Buttons containing complex inner layouts (like `StackPanel`s with icons and text) or emoji-based content fail to automatically synthesize an accessible name for screen readers, unlike simple text-only buttons.
**Action:** Always add `AutomationProperties.Name` to any Button that uses a nested layout structure or emojis to ensure screen readers correctly announce the button's intent.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-22 - [WPF Accessibility: Nested Layouts & Emojis in Buttons]
**Learning:** Screen readers struggle to announce a clear, concise action for WPF Buttons that contain complex nested layouts (e.g., a `StackPanel` containing both a visual `Path` and a `TextBlock`) or emojis in their `Content` property. Emojis can cause confusing verbal output, and nested text might not be reliably aggregated into a single descriptive action.
**Action:** Always add an explicit `AutomationProperties.Name` to buttons containing emojis or complex/nested visual layouts to ensure screen readers announce a clean, text-only description of the action.

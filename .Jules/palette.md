## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-06-23 - [WPF Accessibility: Screen Readers and Emojis]
**Learning:** Screen readers may read out emojis included in the `Content` property of a Button, which can lead to confusing or verbose announcements (e.g., "Magnifying glass Test Connection"). Furthermore, typical WPF dialog buttons do not automatically map to standard keys.
**Action:** Always add `AutomationProperties.Name` without emojis for controls that contain emojis in their content to ensure clean screen reader text. Always add `IsDefault="True"` for primary submit actions and `IsCancel="True"` for close/cancel actions to enable standard keyboard navigation.

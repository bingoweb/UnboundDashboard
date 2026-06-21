## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-06-21 - [WPF Accessibility: Dialog Key Mapping and Emojis]
**Learning:** By default, WPF dialog buttons do not map to standard keyboard keys (Enter/Escape). Also, emojis in button content should be stripped from `AutomationProperties.Name` for clean screen reader announcements.
**Action:** Always add `IsDefault="True"` to primary actions and `IsCancel="True"` to close/cancel actions. Ensure explicit emoji-free `AutomationProperties.Name` attributes.

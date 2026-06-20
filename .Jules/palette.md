## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.
## 2024-06-20 - Default Button Keyboard Navigation
**Learning:** By default, WPF dialog buttons do not map to standard keyboard keys (Enter/Escape). To support intuitive keyboard navigation, `IsDefault="True"` must be added to the primary submit button and `IsCancel="True"` to the close/cancel button. Emojis in button content also disrupt screen readers unless `AutomationProperties.Name` is applied to override the content.
**Action:** Always verify `IsDefault` and `IsCancel` mappings in WPF modal dialogs, and ensure `AutomationProperties.Name` is defined for emoji-containing buttons to provide clean text-only announcements.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-06-29 - [WPF Accessibility: Dialog Key Bindings and Emoji Labels]
**Learning:** By default, WPF dialog buttons do not map to standard keyboard keys (Enter/Escape), hindering keyboard navigation. Furthermore, screen readers will announce emojis inside buttons (e.g., 'high voltage sign Kaydet ve Bağlan'), adding unnecessary noise.
**Action:** Always add `IsDefault="True"` to the primary submit button and `IsCancel="True"` to the close/cancel button in WPF dialogs. For controls with decorative emojis, omit the emojis in the explicitly defined `AutomationProperties.Name`.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.
## 2026-07-05 - [WPF Accessibility: Screen Reader & Keyboard Nav on Complex Buttons]
**Learning:** WPF buttons with complex content (e.g. StackPanel with icon + text) or emojis are not properly announced by screen readers. Furthermore, dialogs need explicit IsCancel/IsDefault mapping for ESC/ENTER keyboard navigation.
**Action:** Always explicitly set clean text-only AutomationProperties.Name on buttons with nested layouts or emojis. Always assign IsCancel=True to close buttons and IsDefault=True to primary actions in Dialogs.

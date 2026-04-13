## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [Confirmation Dialogs for Destructive Actions]
**Learning:** Implementing confirmation dialogs () for destructive actions like flushing caches or restarting services is a critical UX safeguard to prevent accidental interruptions.

## 2024-05-23 - [Confirmation Dialogs for Destructive Actions]
**Learning:** Implementing confirmation dialogs (MessageBox.Show) for destructive actions like flushing caches or restarting services is a critical UX safeguard to prevent accidental interruptions.
**Action:** Always prompt for confirmation before executing any action that could result in data loss or service disruption, ensuring the language matches the application's locale.

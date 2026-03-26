## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF Accessibility: Complex Buttons & Destructive Actions]
**Learning:** Buttons containing emojis or complex nested layouts (like a StackPanel with an icon and text) are not reliably announced by screen readers without explicit ARIA labels. Also, destructive actions (like flushing a DNS cache or restarting a server) without confirmations lead to accidental disruptions and poor UX.
**Action:** Always add `AutomationProperties.Name` to buttons that contain emojis or complex layouts. Wrap destructive commands (e.g., `FlushCommand`, `RestartCommand`) in a confirmation dialog (e.g., `MessageBox.Show`) before executing.

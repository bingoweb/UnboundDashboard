## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [UX/Safety: Destructive Actions Confirmation]
**Learning:** Destructive actions like flushing DNS cache or restarting network services cause immediate real-world effects. Without an explicit confirmation step, accidental clicks lead to immediate, disruptive network downtime.
**Action:** Always wrap critical/destructive commands (e.g., in ViewModel RelayCommands) with a `MessageBox.Show` or equivalent confirmation dialog, providing clear context about the potential impact of the action before proceeding.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF UX: Destructive Action Confirmations]
**Learning:** Actions that disrupt the network or destroy data (like flushing DNS cache or restarting the server) can easily be clicked by accident if they are just standard buttons on a dashboard. Immediate execution leads to poor UX.
**Action:** Always add a confirmation dialog (e.g., `MessageBox.Show`) before executing destructive or disruptive commands to prevent accidental interruptions.

## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.
## 2025-03-09 - Destructive Action Confirmations
**Learning:** Destructive system operations like flushing the DNS cache or restarting the DNS resolver cause immediate network disruption without user confirmation, leading to accidental outages during monitoring.
**Action:** Always add explicit user confirmation dialogs (e.g., `MessageBox.Show` with `YesNo`) for commands that interrupt service availability or erase historical metrics, providing a safety net for fast-paced operational dashboards.

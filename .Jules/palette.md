## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2026-04-17 - [Destructive Action Confirmations]
**Learning:** Accidental clicks on destructive or disruptive actions (like clearing cache or restarting services) can lead to unintended network interruptions or data loss.
**Action:** Always add a confirmation dialog (e.g., `MessageBox.Show`) before executing shell commands related to destructive/disruptive UI actions.

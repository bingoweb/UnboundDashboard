## 2024-05-22 - [WPF Accessibility: Unlabeled Inputs]
**Learning:** WPF TextBoxes and PasswordBoxes do not automatically associate with nearby TextBlocks acting as labels. Screen readers will read "TextBox" without context, making login forms inaccessible.
**Action:** Always add `AutomationProperties.Name` to input controls and icon-only buttons if they are not explicitly labeled by `AutomationProperties.LabeledBy`.

## 2024-05-23 - [WPF UX: Destructive Network Actions]
**Learning:** Actions that disrupt network connectivity or clear critical state (like DNS cache flushes or restarting network services) can cause immediate user panic if executed instantly without confirmation.
**Action:** Always wrap destructive or disruptive network commands with a confirmation dialog (e.g. `MessageBox.Show`) to verify intent and set expectations about potential interruptions.

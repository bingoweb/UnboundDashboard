## 2024-03-24 - Destructive Action Confirmations
**Learning:** Destructive or disruptive actions in the UI (like flushing DNS cache or restarting the server) can cause unintended interruptions. They should always have a confirmation dialog.
**Action:** Always wrap destructive or disruptive `ICommand` actions in the ViewModel with a confirmation prompt (e.g., `MessageBox.Show(..., MessageBoxButton.YesNo)`) before executing the backend command.

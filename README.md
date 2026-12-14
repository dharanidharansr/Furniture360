# Furniture360

Furniture360 is a retail and wholesale furniture trading company
specialising in solid wood furniture.

## Customisations (3)

### 1. Real-Time Backorder Tracking

- Used Socket.IO to display pending Sales Orders in real time.
- Implemented `doc_events` hooks to monitor positive stock movements.
- Created a custom dialog box to notify users about pending Sales
  Orders when stock becomes available(used app_include_js hook).

### 2. Daily Sales Overview via Telegram

- Configured a scheduler event to trigger daily sales updates.
- Calculated the total value of today's Sales Orders and Sales Invoices.
- Integrated the Telegram Bot API to send the daily sales summary.

### 3. Pre-Delivery Packing Checklist

- Created a custom DocType called **Dispatch Evidence** to verify
  packing quality before delivery.
- Implemented server-side validation to allow Delivery Note submission
  only after packing approval is completed.
### Installation

You can install this app using the [bench](https://github.com/frappe/bench) CLI:

```bash
cd $PATH_TO_YOUR_BENCH
bench get-app $URL_OF_THIS_REPO --branch version-16
bench install-app furniture360
```

### Contributing

This app uses `pre-commit` for code formatting and linting. Please [install pre-commit](https://pre-commit.com/#installation) and enable it for this repository:

```bash
cd apps/furniture360
pre-commit install
```

Pre-commit is configured to use the following tools for checking and formatting your code:

- ruff
- eslint
- prettier
- pyupgrade
### CI

This app can use GitHub Actions for CI. The following workflows are configured:

- CI: Installs this app and runs unit tests on every push to `develop` branch.
- Linters: Runs [Frappe Semgrep Rules](https://github.com/frappe/semgrep-rules) and [pip-audit](https://pypi.org/project/pip-audit/) on every pull request.


### License

mit

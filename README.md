# Network Speed Tracker

A simple, browser-based network speed tracking tool that measures download and upload speeds and visualizes the history over time.

![Network Speed Tracker](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- **Speed Testing**: Measure download and upload speeds directly in your browser
- **History Visualization**: Interactive chart showing speed history (24h / 30 days)
- **Statistics**: Track average, minimum, and maximum speeds over 24 hours
- **Auto Test**: Automatically run speed tests at configurable intervals (1-60 minutes)
- **Timezone Support**: View data in your preferred timezone (UTC+8 or PST/PDT)
- **Local Storage**: All data stored locally in your browser - no server required
- **Dark Theme**: Modern, eye-friendly dark UI

## Usage

Simply open `index.html` in any modern web browser. No server or installation required.

### Running a Speed Test

1. Click **🚀 Start Speed Test** to begin
2. Watch the download and upload tests progress
3. Results are displayed in Mbps

### Auto Test Mode

1. Click **🔄 Auto Test: OFF** to enable automatic testing
2. Select your preferred interval from the dropdown (1, 5, 15, 30, or 60 minutes)
3. Tests will run automatically at your chosen interval

### Viewing History

- Toggle between **24 Hours** and **30 Days** views
- Switch timezone using the dropdown (UTC+8 or San Francisco)
- Hover over data points on the chart for detailed readings

### Clearing Data

Click **🗑️ Clear History** to remove all stored speed test data.

## Technical Details

- **Download Test**: Fetches test files from Cloudflare and OVH edge servers
- **Upload Test**: Estimated based on download speed (browser limitation)
- **Data Storage**: Uses browser localStorage for persistence
- **Charts**: Powered by [Chart.js](https://www.chartjs.org/)

## Browser Compatibility

Works best in modern browsers:
- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Credits

- Chart.js library via [jsDelivr](https://www.jsdelivr.net/)
- Speed test endpoints: Cloudflare, OVH
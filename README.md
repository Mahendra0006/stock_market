# Stock Market Analysis Dashboard

![Stock Market Dashboard](assets/stock-market-dashboard.png)

A responsive web application for tracking and analyzing stock market data in real-time. Visualize stock prices, view detailed statistics, and track your favorite stocks with an intuitive interface.

## 🌟 Features

- **Real-time Stock Data**: Get up-to-date stock prices and historical data
- **Interactive Charts**: Beautifully rendered charts with zoom and hover details
- **Multiple Time Frames**: View data in different time ranges (1D, 1W, 1M, 3M, 1Y, 5Y)
- **Stock Details**: Comprehensive overview including key statistics and company information
- **Responsive Design**: Works on desktop and mobile devices
- **Dark/Light Mode**: Toggle between different themes for better visibility

## 🚀 Technologies Used

- **Frontend**:
  - HTML5, CSS3, JavaScript (ES6+)
  - [Chart.js](https://www.chartjs.org/) - For interactive charts
  - [Tailwind CSS](https://tailwindcss.com/) - For responsive design
  - [date-fns](https://date-fns.org/) - For date manipulation

- **Data Source**:
  - [Alpha Vantage API](https://www.alphavantage.co/) - For real-time and historical stock data

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Mahendra0006/stock_market.git
   cd stock_market
   ```

2. Open `index.html` in your preferred web browser

## 🔧 Configuration

To use your own Alpha Vantage API key:

1. Sign up for a free API key at [Alpha Vantage](https://www.alphavantage.co/support/#api-key)
2. Create a `.env` file in the project root
3. Add your API key:
   ```
   ALPHA_VANTAGE_API_KEY=your_api_key_here
   ```

## 🎯 Usage

1. **Select a Stock**: Click on any stock from the list to view its details
2. **Change Time Frame**: Use the time range buttons (1W, 1M, 3M, etc.) to adjust the chart
3. **View Details**: Check the stock details section for key metrics and company information
4. **Hover for Details**: Hover over the chart to see price points and dates

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile devices

## 📂 Project Structure

```
stock_market/
├── assets/           # Images and other static assets
├── css/              # Stylesheets
│   └── style.css     # Main styles
├── js/               # JavaScript files
│   ├── api.js        # API calls and data fetching
│   ├── app.js        # Main application logic
│   ├── chart.js      # Chart configuration and rendering
│   └── utils.js      # Utility functions
├── index.html        # Main HTML file
└── README.md         # This file
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Alpha Vantage](https://www.alphavantage.co/) for providing the stock market data API
- [Chart.js](https://www.chartjs.org/) for the amazing charting library
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework

## 📬 Contact

Mahendra - [@mahendra_github](https://github.com/Mahendra0006)

Project Link: [https://github.com/Mahendra0006/stock_market](https://github.com/Mahendra0006/stock_market)

# QuantVision AI - Stock Market Intelligence Dashboard

A production-ready, real-time stock market intelligence dashboard with AI-powered predictions, technical analysis, and live market data integration.

## 🚀 Key Features

### Real-Time API Integration
- **Live Stock Data**: Fetches real-time quotes, prices, and market data via Alpha Vantage API
- **No Hardcoded Values**: All stock prices and indicators are dynamically fetched per API request
- **Historical Data**: Access to daily and intraday time series data
- **Technical Indicators**: RSI, MACD, Moving Averages (SMA 20, SMA 50)

### AI-Powered Predictions
- **Direction Prediction**: UP/DOWN predictions based on multiple technical indicators
- **Confidence Score**: AI-calculated confidence level (0-100%)
- **Risk Assessment**: Automatic risk evaluation (LOW/MEDIUM/HIGH)
- **Target Prices**: Calculated target price and stop-loss recommendations
- **Signal Analysis**: Detailed breakdown of 6+ technical signals

### Professional Features
- **Stock Search**: Search and select from thousands of stocks
- **Interactive Charts**: Price, volume, and OHLC visualization
- **Watchlist**: Track multiple stocks simultaneously
- **Responsive Design**: Works on desktop and mobile devices
- **Real-time Updates**: Refresh data with a single click

## 🔧 Setup Instructions

### Getting Your Free API Key

1. Visit [Alpha Vantage](https://www.alphavantage.co/support/#api-key)
2. Enter your email to get a free API key instantly
3. Copy your API key

### Installing Your API Key

Open `/src/app/services/stockApi.ts` and replace the demo key:

```typescript
// Line 5
const API_KEY = 'YOUR_API_KEY_HERE'; // Replace with your Alpha Vantage API key
```

### API Limitations

**Demo Key (`demo`):**
- Limited to specific demo stocks (IBM, etc.)
- Good for testing the application

**Free Key:**
- 25 API requests per day
- 5 API requests per minute
- Perfect for personal use and development

**Premium Keys:**
- Higher rate limits available at [Alpha Vantage Pricing](https://www.alphavantage.co/premium/)

## 📊 Technical Indicators Explained

### RSI (Relative Strength Index)
- **< 30**: Oversold (potential buy signal)
- **> 70**: Overbought (potential sell signal)
- **30-70**: Neutral zone

### MACD (Moving Average Convergence Divergence)
- **MACD > Signal**: Bullish momentum
- **MACD < Signal**: Bearish momentum
- **Histogram**: Strength of the trend

### Moving Averages
- **Price > SMA 20 & SMA 50**: Strong uptrend
- **Price < SMA 20 & SMA 50**: Strong downtrend
- **Golden Cross**: SMA 20 crosses above SMA 50 (bullish)
- **Death Cross**: SMA 20 crosses below SMA 50 (bearish)

## 🎯 AI Prediction Engine

The prediction engine analyzes:
1. **RSI Signals** - Overbought/oversold conditions
2. **MACD Signals** - Momentum and trend direction
3. **Moving Averages** - Price position relative to MAs
4. **Price Momentum** - Recent price changes
5. **Volume Analysis** - Trading volume vs average
6. **Price Patterns** - Higher highs/lows patterns

Each signal is weighted and combined to generate:
- **Direction**: UP or DOWN
- **Confidence**: 50-95% based on signal agreement
- **Risk Level**: Based on volatility and confidence
- **Target Price**: Potential price movement
- **Stop Loss**: Risk management level

## 🛠️ Technology Stack

- **React 18** - UI framework
- **TypeScript** - Type safety
- **Tailwind CSS v4** - Styling
- **Recharts** - Data visualization
- **Radix UI** - UI components
- **Lucide React** - Icons
- **Sonner** - Toast notifications

## 📱 Usage

1. **Search for a stock**: Use the search bar to find any stock by symbol or name
2. **View real-time data**: See live prices, changes, and market stats
3. **Analyze indicators**: Review technical indicators and charts
4. **Get AI predictions**: View AI-powered direction predictions with confidence scores
5. **Build watchlist**: Add stocks to track multiple positions
6. **Refresh data**: Click refresh to get the latest market data

## 🔒 Important Disclaimers

- **Not Financial Advice**: This tool is for educational and informational purposes only
- **No Trading Recommendations**: Predictions are AI-generated and should not be used as sole basis for trading decisions
- **Market Risk**: Stock trading involves risk of loss. Always do your own research
- **API Limitations**: Real-time data subject to API rate limits and delays

## 🌟 Recommended Stocks to Try

Popular stocks that work well with the platform:
- **Tech**: AAPL, MSFT, GOOGL, AMZN, META, TSLA, NVDA
- **Finance**: JPM, BAC, GS, V, MA
- **Healthcare**: JNJ, PFE, UNH, ABBV
- **Consumer**: WMT, PG, KO, MCD, NKE
- **Energy**: XOM, CVX, COP

## 📈 Future Enhancements

Potential improvements:
- Multiple timeframe analysis (1D, 1W, 1M, 3M, 1Y)
- More technical indicators (Bollinger Bands, Fibonacci, etc.)
- Portfolio tracking and P&L calculation
- News sentiment analysis
- Alerts and notifications
- Export reports and analysis
- Compare multiple stocks side-by-side

## 🤝 Support

For issues or questions about:
- **API Integration**: Check Alpha Vantage [documentation](https://www.alphavantage.co/documentation/)
- **Technical Issues**: Review browser console for error messages
- **Rate Limits**: Consider upgrading your API key or implementing caching

---

**Built with ❤️ using live API integration - No hardcoded stock data!**

# SpikeTrade - Sophisticated Spike Trading Application

## Overview
SpikeTrade is a machine learning-powered trading signal analysis system designed to identify and act on market "spikes" while preventing redundant trades from the same market movement. Its core innovation lies in intelligent spike filtering with a standard deviation-based cooldown override mechanism, ensuring that only significant new spikes trigger trading actions. The project aims to provide a robust, configurable, and ML-enhanced platform for automated spike trading.

## User Preferences
- Conservative approach to spike filtering (avoid false positives)
- Comprehensive logging for debugging and analysis
- Configuration-driven behavior (avoid hard-coded values)
- Machine learning enhanced when training data available

## System Architecture

### UI/UX Decisions
The application features a GUI accessible via VNC in the Replit environment.
- **Default Z-Threshold Configuration**: Standard deviation (z_threshold) defaults for all ROC spike parameters (Price, RSI, OBV, MFI, %B, VWAP) are set to 0.6 for more sensitive detection.
- **Compact Ticker Card Display**: Streamlined horizontal layout for ticker cards, reducing overall height for a chart-like appearance. Includes active signal variables display.
- **Analytics Tab**: Enhanced with interactive action buttons (Refresh, Export to CSV, Filter View) and a quick stats bar. Detailed tables provide granular insights into root spikes, uptrends, and downtrends with timestamps.
- **Configuration Tab Reorganization**: Parameters are logically grouped by their corresponding signal rules, with integrated enable/disable checkboxes for better user experience and two-way synchronization with the Signal Rules tab.

### Technical Implementations
- **Sell Warning System** (October 31, 2025): Detects impending price declines based on negative ROC acceleration patterns across all 8 indicators. Calculates decline probability from price decline severity and negative indicator count. Sends comprehensive notifications (email/SMS/Windows) with position-aware warnings to preserve profits or avoid bad entries.
- **Enhanced Notification Statistics** (October 31, 2025): All buy/sell signal notifications now display comprehensive indicator data including all 8 ROC values with directional indicators, raw indicator values (RSI, MFI, ADX, %B, ATR Ratio), and active signal rules from configuration. Provides final review opportunity with complete context before acting on signals.
- **Intelligent Spike Filtering**: Prevents multiple trades from the same market spike using a standard deviation-based cooldown override. This mechanism compares new spikes against a prototypical baseline, only allowing new signals if they significantly exceed previous ones based on a configurable standard deviation threshold.
- **Trend Sequence Analysis ML Enhancement**: Introduces a `Trend Window Manager` to analyze larger bodies of spikes over configurable time windows. It detects trend direction (up/down/sideways), identifies root spikes, classifies piggyback spikes, and detects exhaustion or failure patterns. This is powered by three new ML models: `trend_direction_classifier`, `piggyback_phase_classifier`, and `failure_predictor`.
- **Dynamic Warmup Data Points**: Allows users to update `warmup_data_points` dynamically without restarting the application.
- **Backtest Performance Optimization**: Replaced `df.iterrows()` with `df.itertuples()` for significant speed improvement in backtesting.

### Feature Specifications
- **Spike Cooldown Override**: Prevents duplicate trades within a `spike_reuse_cooldown_minutes` period unless a new spike exceeds the previous by a `spike_cooldown_stddev_threshold` (z-score comparison).
- **Prototypical Spike System**: Maintains rolling statistics (mean, standard deviation) for the last 100 spikes for each (symbol, spike_type) pair, which can be enhanced with ML-learned characteristics.
- **Conservative Override Logic**: Requires a minimum of 5 historical samples and a standard deviation greater than 0.01 before activating standard deviation-based overrides to prevent false positives during the warm-up period.
- **Configuration Validation**: A robust system (`src/config_validator.py`) enforces type safety, range validation, and supports legacy parameter migration for all trading parameters, including spike cooldown settings.

### System Design Choices
- **Modular Architecture**: Core components include `Configuration System`, `Spike Analysis Engine` (`SpikeQualityGate`, `SpikeAnalyzer`), and `Trading Components` (`QuestradeClient`, `AutomaticSpikeLabeler`, `TradeTracker`).
- **ML Integration**: Leverages RandomForest classifiers for spike quality, root spike detection, and trend analysis, with the ability to enhance prototypical spike tracking with ML-learned characteristics.
- **Data Persistence**: Key application data such as `spike_history.pkl`, `ml_models.pkl`, `trade_history.json`, and `trading_settings.json` are persisted for continuity and analysis.

## External Dependencies
- **Questrade API**: Integrated via `src/questrade_client.py` for live trading and market data access.
- **Python Libraries**: `matplotlib`, `numpy`, `pandas`, `pillow`, `requests`, `scikit-learn`, `yfinance` are used for data processing, analysis, machine learning, and visualization.
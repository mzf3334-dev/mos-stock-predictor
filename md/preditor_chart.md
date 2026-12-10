# Stock Prediction Charts and Indicators / 股票預測圖表及指標

This reference lists commonly used chart types, indicators, and price patterns
for assessing whether a stock may rise or fall. These tools describe historical
market behavior; none guarantees future returns.

本文件列出常用的圖表類型、技術指標及價格形態，用於評估股票未來可能上升或下跌。
這些工具描述的是歷史市場行為，並不能保證未來回報。

## Price Charts / 價格圖表

| Chart name / 圖表名稱 | Main purpose / 主要用途 | Principle / 原理 | Author / origin / 作者或起源 |
| --- | --- | --- | --- |
| [Candlestick Chart / 蠟燭圖（K線圖）](https://chartschool.stockcharts.com/table-of-contents/chart-analysis/candlestick-charts/introduction-to-candlesticks) | Identify short-term price direction and possible reversals.<br>識別短期價格方向及可能的轉勢。 | Each candle shows the open, high, low, and close for a period. Traders interpret the body, shadows, and candle combinations in the context of the prevailing trend.<br>每根蠟燭顯示一個時段的開市價、最高價、最低價及收市價。交易者結合當前趨勢解讀燭身、影線及蠟燭組合。 | Developed in Japan; the original inventor is uncertain.<br>起源於日本；原創者不詳。 |
| [Heikin-Ashi Chart / 平均K線圖](https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-types/heikin-ashi-candlesticks) | Visualize trends while reducing short-term noise.<br>減少短期雜訊，突出走勢。 | Candles use averaged current and previous-period prices; successive rising or falling candles can highlight a trend. The displayed values are smoothed, not actual market prices.<br>蠟燭使用當前及上一時段的平均價格；連續上升或下跌的蠟燭可突出趨勢。顯示數值經過平滑處理，並非實際市場價格。 | Japanese charting method; no reliably established individual inventor.<br>日本圖表方法；沒有可靠記錄確認個別發明者。 |
| [Renko Chart / 磚形圖](https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-types/renko-charts) | Highlight price trends and potential reversals.<br>突出價格趨勢及可能的轉勢。 | A new brick appears when price moves by a specified amount; time is not the primary axis. A change in brick direction may indicate a reversal.<br>價格變動達到指定幅度時才會出現新磚塊；時間不是主要軸線。磚塊方向改變可能顯示轉勢。 | Japanese charting method; no reliably established individual inventor.<br>日本圖表方法；沒有可靠記錄確認個別發明者。 |
| [Point and Figure Chart / 點數圖](https://chartschool.stockcharts.com/table-of-contents/chart-analysis/point-and-figure-charts) | Identify directional moves, support, resistance, and breakouts.<br>識別價格方向、支持位、阻力位及突破。 | Columns of Xs and Os represent rising and falling prices in predefined increments; small moves are filtered out. Breakouts can suggest a change or continuation in direction.<br>X 和 O 欄分別以預設幅度表示價格上升及下跌，並過濾較小的變動。突破可能顯示方向改變或延續。 | Developed by early market practitioners; no reliably established individual inventor.<br>由早期市場實務者發展；沒有可靠記錄確認個別發明者。 |

## Technical Indicators and Overlays / 技術指標及圖表疊加指標

| Chart name / 圖表名稱 | Main purpose / 主要用途 | Principle / 原理 | Author / origin / 作者或起源 |
| --- | --- | --- | --- |
| [Moving Averages (SMA and EMA) / 移動平均線（簡單及指數）](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/moving-averages-simple-and-exponential) | Identify trend direction and possible changes in trend.<br>識別趨勢方向及可能的趨勢變化。 | An SMA averages prices over a window; an EMA gives more weight to recent prices. A shorter average crossing above or below a longer one can suggest bullish or bearish momentum, respectively.<br>簡單移動平均線（SMA）計算指定期間的平均價格；指數移動平均線（EMA）給予近期價格較高權重。短期均線向上或向下穿越長期均線，分別可能顯示看漲或看跌動能。 | General statistical methods; no single inventor established for stock-chart use.<br>一般統計方法；應用於股票圖表的發明者並無定論。 |
| [Moving Average Convergence Divergence (MACD) / 移動平均線收斂背離指標](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/macd-moving-average-convergence-divergence-oscillator) | Assess trend momentum and potential direction changes.<br>評估趨勢動能及可能的方向變化。 | MACD subtracts a longer EMA from a shorter EMA. Crossings of its signal line and divergences from price may indicate shifts in momentum.<br>MACD 以較短期 EMA 減去較長期 EMA。穿越訊號線及與價格出現背離，可能顯示動能轉變。 | Gerald Appel / 傑拉爾德·阿佩爾。 |
| [Relative Strength Index (RSI) / 相對強弱指數](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/relative-strength-index-rsi) | Assess momentum and possible overbought or oversold conditions.<br>評估動能及可能的超買或超賣狀況。 | RSI compares smoothed gains and losses on a 0–100 scale. Extreme readings and divergences can warn of a possible reversal, but can persist in strong trends.<br>RSI 在 0–100 的範圍內比較平滑後的升幅與跌幅。極端數值及背離可能提示轉勢，但在強勢趨勢中可能持續出現。 | J. Welles Wilder Jr. / 小威爾斯·懷爾德。 |
| [Stochastic Oscillator / 隨機指標](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/stochastic-oscillator-fast-slow-and-full) | Identify momentum shifts and possible reversals.<br>識別動能轉變及可能的轉勢。 | Compares the close with the period's high-low range. Crossovers and divergences in the oscillator may suggest changing momentum.<br>比較收市價與指定期間的高低價範圍。指標線交叉及背離可能顯示動能變化。 | George C. Lane / 喬治·C·萊恩。 |
| [Bollinger Bands / 布林通道](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/bollinger-bands) | Assess volatility and possible breakout conditions.<br>評估波動性及可能的突破狀況。 | Bands are placed a chosen number of standard deviations above and below a moving average. Narrowing bands indicate reduced volatility; a subsequent breakout may be up or down. A band touch alone is not a reversal signal.<br>通道上下軌位於移動平均線上下指定標準差的位置。通道收窄表示波動減少；其後可向上或向下突破。單獨觸及通道並不構成轉勢訊號。 | John Bollinger / 約翰·布林格。 |
| [Ichimoku Cloud / 一目均衡表](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/ichimoku-cloud) | Assess trend, momentum, and potential support or resistance.<br>評估趨勢、動能及潛在支持或阻力。 | Lines derived from high-low midpoints form a cloud. Price above the cloud is commonly interpreted as bullish and below it as bearish; the cloud's forward placement is not a guaranteed forecast.<br>由高低價中點計算的線條形成雲層。價格在雲層之上通常視為看漲，在雲層之下則視為看跌；雲層向前繪製並不保證預測結果。 | Goichi Hosoda / 細田悟一。 |
| [Parabolic SAR / 拋物線轉向指標](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-overlays/parabolic-sar) | Follow an existing trend and flag possible reversals.<br>追蹤現有趨勢並提示可能的轉勢。 | A trailing marker moves below rising prices or above falling prices; a price crossing can switch the marker's side. Sideways markets can produce false signals.<br>追蹤標記在上升價格下方或下跌價格上方移動；價格穿越標記可使標記轉到另一側。橫行市況可能產生假訊號。 | J. Welles Wilder Jr. / 小威爾斯·懷爾德。 |
| [Average Directional Index (ADX) and Directional Indicators / 平均方向指數及方向指標](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/average-directional-index-adx) | Assess trend strength and, with the directional indicators, its direction.<br>評估趨勢強度，並配合方向指標判斷方向。 | ADX measures strength rather than direction. The relative positions of +DI and -DI indicate which directional movement is stronger.<br>ADX 衡量趨勢強度而非方向。+DI 和 -DI 的相對位置顯示哪一方向的走勢較強。 | J. Welles Wilder Jr. / 小威爾斯·懷爾德。 |
| [On-Balance Volume (OBV) / 能量潮](https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/on-balance-volume-obv) | Evaluate volume pressure and potential confirmation or divergence.<br>評估成交量壓力，以及可能的趨勢確認或背離。 | Volume is added on an up-close and subtracted on a down-close. A rising or falling OBV can be compared with the price trend for confirmation or divergence.<br>收市價上升時加上成交量，下跌時則減去成交量。可比較 OBV 的升跌與價格趨勢，以觀察確認或背離。 | Joseph Granville / 約瑟夫·葛蘭碧。 |

## Price Patterns / 價格形態

Patterns are identified on a price chart rather than being separate chart types.
The directional interpretations below are conventional, not guarantees; a
breakout can fail or reverse. [Pattern reference](https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns).

價格形態是在價格圖表上識別的走勢，而非獨立的圖表類型。以下方向解讀屬於慣常
用法，並非保證；突破可能失敗或逆轉。[形態參考資料](https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns)。

| Chart name / 圖表名稱 | Main purpose / 主要用途 | Principle / 原理 | Author / origin / 作者或起源 |
| --- | --- | --- | --- |
| Head and Shoulders Top / 頭肩頂 | Identify a possible bearish reversal.<br>識別可能的看跌轉勢。 | Three peaks form with the middle peak highest. A break below the neckline after an uptrend is commonly treated as bearish confirmation.<br>形成三個高峰，其中中間的高峰最高。上升趨勢後跌破頸線通常被視為看跌確認。 | Traditional chart pattern; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| Inverse Head and Shoulders / 頭肩底 | Identify a possible bullish reversal.<br>識別可能的看漲轉勢。 | Three troughs form with the middle trough lowest. A break above the neckline after a downtrend is commonly treated as bullish confirmation.<br>形成三個低谷，其中中間的低谷最低。下降趨勢後突破頸線通常被視為看漲確認。 | Traditional chart pattern; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| Double Top / 雙頂 | Identify a possible bearish reversal.<br>識別可能的看跌轉勢。 | Two peaks form near a similar level; a break below the intervening trough suggests weakening demand.<br>兩個高峰形成於相近水平；跌破兩峰之間的低谷可能顯示需求減弱。 | Traditional chart pattern; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| Double Bottom / 雙底 | Identify a possible bullish reversal.<br>識別可能的看漲轉勢。 | Two troughs form near a similar level; a break above the intervening peak suggests strengthening demand.<br>兩個低谷形成於相近水平；突破兩谷之間的高峰可能顯示需求增強。 | Traditional chart pattern; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| Ascending Triangle / 上升三角形 | Assess a possible bullish breakout.<br>評估可能的向上突破。 | Rising lows converge toward horizontal resistance. A sustained break above resistance is commonly interpreted as bullish, although a downside break is also possible.<br>逐漸上升的低點趨向水平阻力位。持續突破阻力通常被解讀為看漲，但亦可能向下突破。 | Traditional chart pattern; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| Descending Triangle / 下降三角形 | Assess a possible bearish breakout.<br>評估可能的向下突破。 | Falling highs converge toward horizontal support. A sustained break below support is commonly interpreted as bearish, although an upside break is also possible.<br>逐漸下降的高點趨向水平支持位。持續跌破支持通常被解讀為看跌，但亦可能向上突破。 | Traditional chart pattern; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| Symmetrical Triangle / 對稱三角形 | Assess a potential breakout in either direction.<br>評估向上或向下突破的可能性。 | Lower highs and higher lows create converging boundaries. The direction of a subsequent breakout, rather than the triangle alone, provides the directional signal.<br>較低的高點與較高的低點形成收斂邊界。方向訊號來自其後的突破方向，而非單靠三角形本身。 | Traditional chart pattern; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| Flag and Pennant / 旗形及三角旗形 | Identify possible continuation of an existing trend.<br>識別現有趨勢可能延續的情況。 | A sharp move is followed by a brief consolidation. A breakout in the prior direction may signal continuation; a breakout in the opposite direction may invalidate the setup.<br>急升或急跌後出現短暫整固。沿原有方向突破可能顯示趨勢延續；反方向突破則可能使形態失效。 | Traditional chart patterns; no single inventor established.<br>傳統圖表形態；沒有確認單一發明者。 |
| [Cup with Handle / 杯柄形態](https://chartschool.stockcharts.com/table-of-contents/chart-analysis/chart-patterns/cup-with-handle) | Identify a possible bullish continuation.<br>識別可能的看漲延續形態。 | A rounded consolidation is followed by a smaller pullback or handle; a breakout above the handle's resistance may signal continuation.<br>圓弧形整固後出現較小的回調，即杯柄；突破杯柄阻力可能顯示趨勢延續。 | William J. O'Neil / 威廉·J·歐尼爾。 |

## Practical Use and Limitations / 實際應用及限制

- These methods can be applied to HK or US stocks, subject to reliable market
  data, trading hours, liquidity, and corporate-action adjustments.
  這些方法可應用於港股或美股，但須考慮市場數據的可靠性、交易時段、流動性及企業行動調整。
- A signal is not a predicted percentage return or a calibrated probability.
  To estimate future returns for 1, 3, or 7 days, 1, 3, or 6 months, or 1
  year, a separately specified and validated forecasting model is needed.
  訊號並非預測的百分比回報或經校準的概率。如要估計未來 1、3、7 日，1、3、6 個月或 1 年的回報，需要另行制定並驗證預測模型。
- Define whether each horizon uses calendar days, trading sessions, or calendar
  months, and how non-trading days are handled. Test each market and horizon
  separately using only information available at the prediction time.
  應定義每個預測期間使用日曆日、交易日還是日曆月，以及如何處理非交易日。每個市場和期間均應獨立測試，並只使用預測當時可取得的資料。
- Backtest on historical data and evaluate on later, out-of-sample data,
  accounting for transaction costs, dividends, stock splits, and selection bias.
  Past performance does not ensure future results.
  應使用歷史數據回測，並以較後期的樣本外數據評估，同時考慮交易成本、股息、拆股及選樣偏差。過往表現並不保證未來結果。
- Combine indicators with other research and risk management. This document is
  educational and is not investment advice.
  應結合其他研究和風險管理使用指標。本文件僅供教育用途，並非投資建議。

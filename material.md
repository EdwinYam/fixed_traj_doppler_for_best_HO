車子沿軌道前進 對於基站 無線電波頻偏移對應到的 都普勒的公式

靠近 最近 到遠離 變化

\---

當車子（行動台）沿著軌道前進並經過一個固定的基站時，無線電波會因為相對運動而產生\*\*都普勒效應（Doppler Effect）\*\*。這會導致接收到的頻率發生偏移（即都普勒頻移，Doppler Shift）。



以下為您推導其數學公式，並分析車子從「靠近」、「最近」到「遠離」時的頻率與頻移變化。



\---



\## 1. 都普勒頻移基本公式



假設基站發射的原始無線電波頻率為 $f\_0$，電波傳播速度為光速 $c$，車子的運動速度為 $v$。



車子軌道與基站的連線之間會有一個夾角 $\\theta$（稱為到達角或離開角）。此時，車子朝向基站方向的有效分量速度為 $v \\cos\\theta$。



都普勒頻移 $\\Delta f$ 的計算公式為：





$$\\Delta f = f\_d \\cdot \\cos\\theta$$



其中，$f\_d$ 是\*\*最大都普勒頻移\*\*（當車子正對基站而來時）：





$$f\_d = \\frac{v}{c} \\cdot f\_0$$



車子實際接收到的頻率 $f$ 則為：





$$f = f\_0 + \\Delta f = f\_0 + f\_d \\cdot \\cos\\theta$$



\---



\## 2. 三個階段的動態變化（靠近 $\\rightarrow$ 最近 $\\rightarrow$ 遠離）



我們定義夾角 $\\theta$：以車子前進方向為基準（$0^\\circ$），當車子朝著基站前進時，隨著距離縮短，夾角 $\\theta$ 會逐漸變大。



\### 階段一：車子由遠處「靠近」基站



\* \*\*幾何關係\*\*：夾角 $\\theta$ 為銳角（$0^\\circ \\le \\theta < 90^\\circ$），因此 $\\cos\\theta > 0$。

\* \*\*頻移變化\*\*：$\\Delta f$ 為\*\*正值\*\*。此時接收頻率 $f > f\_0$（\*\*頻率變高，藍移\*\*）。

\* \*\*趨勢\*\*：當車子從極遠處靠近時，$\\theta$ 接近 $0^\\circ$，$\\Delta f \\approx f\_d$（最大正頻移）。隨著車子越來越靠近基站，夾角 $\\theta$ 快速增大，$\\cos\\theta$ 開始下降，導致\*\*正頻移的幅度逐漸減小\*\*。



\### 階段二：車子到達「最近點」（正切點 / Cross-over point）



\* \*\*幾何關係\*\*：當車子剛好行駛到距離基站最近的位置時，車速方向與基站連線剛好垂直，此時夾角 $\\theta = 90^\\circ$。

\* \*\*頻移變化\*\*：因為 $\\cos(90^\\circ) = 0$，所以 $\\Delta f = 0$。

\* \*\*趨勢\*\*：在這一瞬間，接收頻率剛好等於原始發射頻率（$f = f\_0$）。這是一個\*\*瞬時的交叉點\*\*，頻移在此刻改變符號（由正變負）。



\### 階段三：車子越過最近點，逐漸「遠離」基站



\* \*\*幾何關係\*\*：夾角 $\\theta$ 變成鈍角（$90^\\circ < \\theta \\le 180^\\circ$），因此 $\\cos\\theta < 0$。

\* \*\*頻移變化\*\*：$\\Delta f$ 變為\*\*負值\*\*。此時接收頻率 $f < f\_0$（\*\*頻率變低，紅移\*\*）。

\* \*\*趨勢\*\*：隨著車子越開越遠，$\\theta$ 逐漸趨近於 $180^\\circ$，$\\cos\\theta$ 趨近於 $-1$，負頻移的絕對值越來越大。最終在極遠處，頻移會穩定在 $\\Delta f \\approx -f\_d$（最大負頻移）。



\---



\## 3. 曲線變化總結（S型曲線）



如果將整個過程的\*\*都普勒頻移 $\\Delta f$ 隨時間（或位置）\*\*畫成圖表，它會呈現一條\*\*倒 S 型（Sigmoid 類似形狀）的連續曲線\*\*：



1\. \*\*出發遠處\*\*：水平高位（分佈在 $+f\_d$ 附近）。

2\. \*\*接近最近點時\*\*：斜率變陡，頻移急速向下滑落。

3\. \*\*通過最近點\*\*：瞬間劃過 $0$ 的位置。

4\. \*\*駛離最近點時\*\*：持續急跌，隨後斜率變緩。

5\. \*\*駛向遠處\*\*：最終水平收斂在低位（分佈在 $-f\_d$ 附近）。



> \*\*補充說明\*\*：

> 車子離軌道與基站的「垂直距離」越近（高速鐵路基站通常蓋在鐵軌旁），這個 S 型曲線在最近點附近的\*\*斜率就會越陡峭\*\*。這在無線通訊（如高鐵 5G 專網）中是一個巨大的挑戰，因為基站的接收機必須在極短的時間內鎖定並補償這段劇烈的頻率變化（稱為高都普勒變化率）。

\---

頻偏移 如何計算移動車速

\---

要利用都普勒頻偏移（Doppler Shift, $\\Delta f$）來反推移動車速 $v$，最關鍵的先決條件是：\*\*必須知道車子與基站之間的夾角 $\\theta$（或者車子必須正對/正背向基站行駛）\*\*。



以下是計算車速的數學公式與兩種主要情境：



\---



\### 1. 核心計算公式



根據都普勒效應公式：





$$\\Delta f = \\frac{v}{c} \\cdot f\_0 \\cdot \\cos\\theta$$



將公式移項，解出\*\*車速 $v$\*\* 的計算公式為：





$$v = \\frac{\\Delta f \\cdot c}{f\_0 \\cdot \\cos\\theta}$$



\* $v$ ：車速（公尺/秒，$\\text{m/s}$）

\* $\\Delta f$ ：量測到的頻移量（赫茲，$\\text{Hz}$），可正可負

\* $c$ ：電波傳播速度（光速，約 $3 \\times 10^8 \\text{ m/s}$）

\* $f\_0$ ：基站發射的原始載波頻率（$\\text{Hz}$）

\* $\\theta$ ：車子行駛方向與基站連線的夾角



\---



\### 2. 情境一：車子正對或正背向基站（最簡單的情況）



如果車子行駛在直線上，且基站剛好在軌道正前方或正後方：



\* \*\*正對迎面而來\*\*：$\\theta = 0^\\circ \\implies \\cos(0^\\circ) = 1$

\* \*\*正背向遠離\*\*：$\\theta = 180^\\circ \\implies \\cos(180^\\circ) = -1$



此時不需要考慮角度分量，公式簡化為：





$$v = \\frac{|\\Delta f| \\cdot c}{f\_0}$$



> \*\*舉個例子：\*\*

> 假設基站頻率 $f\_0 = 2 \\text{ GHz}$（即 $2 \\times 10^9 \\text{ Hz}$）。

> 車子迎面而來時，接收端量測到頻率高了 $\\Delta f = +556 \\text{ Hz}$。

> 計算車速：

> 

> $$v = \\frac{556 \\times (3 \\times 10^8)}{2 \\times 10^9} = 83.4 \\text{ m/s}$$

> 

> 

> 

> 換算成時速：$83.4 \\times 3.6 = \\mathbf{300.24 \\text{ km/h}}$（這大約是高鐵的速度）。



\---



\### 3. 情境二：車子沿軌道旁經過（需要考慮幾何角度）



現實中，基站通常與軌道保持一段安全距離（距離 $d$）。當車子前進時，夾角 $\\theta$ 會不斷改變，這稱為\*\*都普勒雷達的餘弦效應（Cosine Effect）\*\*。



此時若要精準計算車速，基站或車載晶片通常會採用以下幾種方法之一：



\* \*\*方法 A：利用「極遠處」的極限值\*\*

當車子離基站還非常遠時，夾角 $\\theta$ 非常接近 $0^\\circ$（$\\cos\\theta \\approx 1$）。此時量測到的頻移會達到最大飽和值 $\\Delta f\_{max}$。直接用最大頻移代入簡化公式即可估算車速。

\* \*\*方法 B：結合 GPS 幾何位置\*\*

如果車子擁有自身的 GPS 位置，且知道基站的精確座標，就能即時計算出兩者之間的距離與當下的夾角 $\\theta$，再帶入完整的公式：



$$v = \\frac{\\Delta f \\cdot c}{f\_0 \\cdot \\cos\\theta}$$





\* \*\*方法 C：觀測頻移隨時間變化的斜率（都普勒變化率）\*\*

當車子經過「最近點」（$\\theta = 90^\\circ$）時，頻移會瞬間從正變負。觀測這一瞬間\*\*頻移下滑的速度（斜率 $0$ 交叉點的導數）\*\*，結合軌道與基站的垂直距離 $d$，也可以在不依賴 GPS 的情況下解出車速。

\---

modem operator TDD 才會有這種效應? 手機multiple beam下要取哪一個頻偏移計算會最準

\---

這裡有兩個非常專業且切中痛點的問題。我們逐一來拆解：



\---



\## 1. TDD 才會有這種效應嗎？FDD 呢？



\*\*答案是：不論是 TDD 還是 FDD，都會有都普勒效應！\*\* 都普勒效應是一個純粹的\*\*物理現象\*\*，只要手機跟基站有相對運動，無線電波就會產生頻偏移，這跟電信商用 TDD（時分雙工）還是 FDD（頻分雙工）的架構無關。



不過，\*\*TDD 和 FDD 在「處理」都普勒頻移時，難易度有很大差別\*\*：



\* \*\*TDD（通道對稱性 Channel Reciprocity）\*\*：

因為 TDD 的下載（DL）和上傳（UL）使用\*\*同一個頻率\*\*。手機在接收下載訊號時算出了 $\\Delta f$，在上傳訊號給基站時，直接在模組內部把頻率反向補償回去就行了。基站收到的訊號就會非常完美。

\* \*\*FDD（頻率不對稱）\*\*：

FDD 的下載和上傳使用\*\*不同的頻率\*\*（例如下載用 $2.1\\text{ GHz}$，上傳用 $1.9\\text{ GHz}$）。因為基底頻率（$f\_0$）不同，\*\*下載量到的頻移，不能直接套用到上傳\*\*！

\* \*\*怎麼辦？\*\* 手機的 Modem 晶片必須透過數學公式進行「頻率等比例縮放」來補償上傳頻率：



$$\\Delta f\_{UL} = \\Delta f\_{DL} \\times \\frac{f\_{UL}}{f\_{DL}}$$







因此，FDD 的晶片算法要多一道換算程序，但兩者都會受到都普勒效應的干擾。







\---



\## 2. 在多天線/多波束（Multiple Beam）下，手機要取哪一個頻偏移計算車速最準？



在 5G（特別是 mmWave 毫米波）或 Massive MIMO 環境下，手機會同時接收到多個波束（Beams），包含直射波與各種建築物的反射波。這時會產生\*\*都普勒擴散（Doppler Spread）\*\*——也就是同一個訊號源，手機卻同時收到多個不同的頻移量。



如果要精準計算「真實車速」，手機的 Modem 晶片必須選擇 \*\*LOS（Line-of-Sight，視線直射波束）\*\*，而不是反射波束（NLOS）。理由如下：



\### 為什麼要選直射波束？



反射波（例如打到大樓再折射到手機）的角度已經改變了，它量到的夾角不是車子對基站的實際幾何夾角 $\\theta$，算出來的車速會完全失真。只有直射波的波束，其頻移才符合我們前面推導的幾何公式。



\### Modem 晶片如何篩選出最準的波束？



晶片通常會透過以下三個指標來抓出這個「黃金波束」：



1\. \*\*最強 RSRP（訊號強度）\*\*：直射波束通常擁有最高的能量（訊號最強）。

2\. \*\*最早到達的訊號（Earliest Arrival Path）\*\*：在通道脈衝響應（CIR）中，直射波走的是直線，距離最短，絕對是\*\*第一個抵達手機天線\*\*的訊號波束。晶片會去抓這個 First Tap（第一波峰）的頻偏移。

3\.  TRS（Tracking Reference Signal，鎖定參考訊號）：5G 晶片會利用基站定期發射的 TRS，專門在一條時間軸上追蹤主要波束的相位變化，藉此過濾掉多餘的反射波雜訊。



\### 總結做法：



手機在多波束下，會\*\*找出 RSRP 最強、且到達時間最早（直射徑）的那根 serving beam（服務波束）\*\*，並以該波束量測到的頻偏移來計算車速。其餘反射波束的頻移則會被視為多路徑干擾（Multipath Interference），由內部的等化器（Equalizer）直接過濾或消除。

\---

tdd 不同beam 頻偏移 要如何mapping的table

\---

在 5G NR 等多波束（Multi-beam）且使用 TDD 模式的系統中，移動晶片（Modem）或基站（gNB）內部確實會建立一個「波束-都普勒頻移對映表」（Beam-Specific Doppler Shift Mapping Table）。



因為車子在移動時，\*\*不同的波束指向不同的空間角度（$\\theta\_i$），所以每一個波束量到的頻偏移（$\\Delta f\_i$）都是獨立且不一樣的\*\*。



以下為您解析這個對映表（Mapping Table）在 TDD 系統中的架構設計、欄位定義以及運作邏輯：



\---



\## 1. 為什麼 TDD 需要這張 Mapping Table？



在 TDD 系統中，上下行（DL/UL）使用相同頻率。當手機在下載（DL）時量測到某個波束的頻移，由於通道對稱性，上傳（UL）時只要\*\*反向補償相同的頻率\*\*即可。



然而，當手機高速移動時，可能會頻繁切換服務波束（Beam Switching）。如果沒有這張表，手機切換到新波束的瞬間就會因為「頻率突變」而斷線。這張表的作用就是\*\*讓晶片記住每個角度的波束當下的頻偏狀態，實現無縫補償\*\*。



\---



\## 2. Mapping Table 的資料結構架構



在晶片的基頻處理器（Baseband）中，這張表通常以暫存器或記憶體陣列的形式存在，基本架構如下：



| 波束識別碼 (Beam ID) | 訊號品質 (RSRP/SINR) | 量測下行頻偏 ($\\Delta f\_{DL}$) | 上行預補償值 ($\\Delta f\_{UL}$) | 狀態標籤 (Status) |

| --- | --- | --- | --- | --- |

| \*\*SSB 0\*\* (假設正前方) | -75 dBm | $+500 \\text{ Hz}$ | $-500 \\text{ Hz}$ | `Active` (最佳直射波) |

| \*\*SSB 1\*\* (假設偏 30°) | -82 dBm | $+433 \\text{ Hz}$ | $-433 \\text{ Hz}$ | `Active` (鄰近波束) |

| \*\*SSB 2\*\* (假設偏 60°) | -90 dBm | $+250 \\text{ Hz}$ | $-250 \\text{ Hz}$ | `Candidate` (備用) |

| \*\*SSB 3\*\* (假設垂直 90°) | -105 dBm | $0 \\text{ Hz}$ | $0 \\text{ Hz}$ | `Invalid` (訊號過弱) |



\* \*\*Beam ID\*\*：通常對應 5G 的 \*\*SSB Index\*\*（同步信號塊索引）或 \*\*CRI\*\*（CSI-RS 資源指標）。

\* \*\*$\\Delta f\_{DL}$\*\*：晶片透過追蹤參考訊號（TRS）或導頻（Pilot）算出的當前下行頻偏移。

\* \*\*$\\Delta f\_{UL}$\*\*：TDD 核心！直接令 $\\Delta f\_{UL} = -\\Delta f\_{DL}$。當手機要用該波束送出射頻訊號給基站時，直接在數位域（Digital Domain）做反向移頻。



\---



\## 3. Mapping Table 的動態維護演算法（Mapping Logic）



這張表不是靜態的，而是隨著車速與幾何位置「即時動態更新」的，運作流程分為三步驟：



```

\[步驟一：DL 訊號輸入] ──> \[步驟二：時域濾波與查表更新] ──> \[步驟三：UL 射頻反向補償]

&#x20; (TRS/CSI-RS 估算)          (滑動平均/卡爾曼濾波)          (TDD 同頻反轉移頻)



```



\### 步驟一：多波束頻偏估算（Multi-beam CFO Estimation）



手機的射頻天線面板（Antenna Panel）在做波束掃描（Beam Sweeping）時，會同時計算多個 Beam 的相位變化率。

利用連續兩個時槽（Slot）的導頻相位差 $\\Delta \\phi$，算出該波束的頻偏：





$$\\Delta f\_{beam} = \\frac{\\Delta \\phi}{2\\pi \\cdot \\Delta t}$$



\### 步驟二：平滑化與填表（Filtering \& Table Update）



無線通道充滿雜訊（如多路徑反射），量到的頻偏會跳動。晶片內部會使用滑動平均濾波器（Moving Average）\*\*或\*\*卡爾曼濾波器（Kalman Filter）來平滑數值，再更新進 Table。



\### 步驟三：查表補償（Look-up \& Compensation）



當 TDD 的時序切換到\*\*上傳時段（UL Slot）\*\*，MAC 層決定使用 `SSB 1` 發送資料：



1\. 晶片立刻查詢 Mapping Table 中的 `SSB 1`。

2\. 讀出 $\\Delta f\_{UL} = -433 \\text{ Hz}$。

3\. 射頻晶片的本振（LO）或數位上變頻（DUC）直接減去 $433 \\text{ Hz}$ 發射出去。



\---



\## 4. 進階：如何用這張表反推「最準的車速」？



如果我們有多個波束的頻偏資料，晶片甚至不需要 GPS，就能利用這張表完成內部交會幾何運算：



已知不同波束的幾何夾角是固定的（出廠時天線陣列的 Beam Pattern 已知，例如 Beam 0 與 Beam 1 差 30°）。

晶片可以從表中拉出兩個訊號最優的波束數據：



\* $\\Delta f\_0 = f\_d \\cdot \\cos(\\theta)$

\* $\\Delta f\_1 = f\_d \\cdot \\cos(\\theta + 30^\\circ)$



\*\*解聯立方程式\*\*，晶片就能同時解出\*\*當前的精確最大都普勒頻移 $f\_d$\*\* 以及 \*\*車子相對於基站的角度 $\\theta$\*\*。一旦 $f\_d$ 解出來了，用前面的公式 $v = \\frac{f\_d \\cdot c}{f\_0}$，就能逆推算出極為精準的真實車速！



請幫我重新整理成完整技術細節

最後的TDD beam mapping table我覺得有點問題?

選RSRP最強還是SINR最好?

不同beam要mapping應該跟他的原生頻率及3gpp定義有關?

因為要考慮每一個frame要取當下RSRP最強 or SINR最好beam對應到的doppler shit，所以選不同最佳beam要有一個換算過程，不然整條doppler offset會上下跳動不穩定



\---

你的懷疑是對的：最後那段「每個 beam 各自存一個 Doppler，切到哪個 beam 就直接用哪個」太粗糙。比較正確的說法是：\*\*Doppler tracking 應該綁在 reference signal / TCI / QCL relation / carrier frequency 上，而不是單純綁在 beam ID 上。\*\*



\## 1. 軌道經過基站的 Doppler 幾何公式



假設車子沿直線軌道前進，基站到軌道的垂直距離為 (d)，車速 (v)，載波頻率 (f\_c)，光速 (c)。令最近點為 (t=0)，車子位置為：



\[

x(t)=vt

]



基站到車子的距離：



\[

r(t)=\\sqrt{x(t)^2+d^2}

]



沿著基站視線方向的徑向速度：



\[

v\_r(t)= -v\\frac{x(t)}{\\sqrt{x(t)^2+d^2}}

]



所以 Doppler shift：



\[

f\_D(t)=\\frac{f\_c}{c}v\_r(t)

= -\\frac{v f\_c}{c}\\frac{vt}{\\sqrt{(vt)^2+d^2}}

]



若車子從左側靠近、右側遠離：



\[

t<0 \\Rightarrow f\_D>0

]



\[

t=0 \\Rightarrow f\_D=0

]



\[

t>0 \\Rightarrow f\_D<0

]



遠處極限：



\[

\\lim\_{t\\to -\\infty} f\_D(t)=+\\frac{v f\_c}{c}

]



\[

\\lim\_{t\\to +\\infty} f\_D(t)=-\\frac{v f\_c}{c}

]



最近點斜率：



\[

\\left.\\frac{df\_D}{dt}\\right|\_{t=0}

= -\\frac{v^2 f\_c}{cd}

]



所以如果知道最近點附近的 Doppler slope 和基站到軌道距離 (d)，可以反推：



\[

v=\\sqrt{\\left|\\frac{df\_D}{dt}\\right|\\frac{cd}{f\_c}}

]



如果只知道遠處最大 Doppler：



\[

v=\\frac{|f\_{D,\\max}|c}{f\_c}

]



\---



\## 2. Modem 量到的不是純 Doppler，而是 total frequency offset



實際 modem 估到的頻偏通常是：



\[

\\hat f\_{\\text{offset}}

======================



f\_D

\+

f\_{\\text{osc,UE-gNB}}

\+

f\_{\\text{residual CFO}}

\+

f\_{\\text{phase noise}}

\+

\\epsilon

]



所以不能把 UE 量到的 CFO 直接等同於車速 Doppler。要算速度，至少要把「UE/gNB oscillator offset」和「common CFO」分離掉。高速場景裡比較可靠的做法是追蹤\*\*Doppler 的時間形狀、斜率、beam/path consistency\*\*，而不是只看單一瞬間 CFO。



\---



\## 3. TDD / FDD 都有 Doppler，不是 TDD 才有



Doppler 是物理現象，TDD、FDD 都會發生。差別在補償方式。



\### TDD



DL/UL 使用同一個 carrier frequency，所以同一路徑上的 Doppler magnitude 大致相同。若 DL 估到的是：



\[

f\_{D,DL}

]



UL 預補償理想上會用反向值：



\[

f\_{\\text{precomp,UL}}\\approx -f\_{D,DL}

]



但實作上不能只看 DL，因為 raw DL CFO 混了 oscillator offset。gNB 也會透過 UL DMRS/SRS/PTRS 再估 UL frequency error。



\### FDD



DL/UL carrier 不同，所以同一車速下 Doppler 會按載波頻率比例縮放：



\[

f\_{D,UL}=f\_{D,DL}\\frac{f\_{c,UL}}{f\_{c,DL}}

]



但注意：\*\*只有 Doppler component 可以這樣縮放\*\*。如果 raw CFO 裡混了 oscillator error，不能整包直接乘比例。



\---



\## 4. 多 beam 下：選 RSRP 最強還是 SINR 最好？



要分目的。



\### 若目的是 beam selection / scheduling



通常不會只用 RSRP。RSRP 表示參考訊號功率；SINR 則把 interference/noise 也算進來。3GPP TS 38.215 對 SS-RSRP / CSI-RSRP 是以對應 reference signal RE 的功率線性平均定義；對 SS-SINR / CSI-SINR 則是 reference signal power 除以 noise/interference power。(\[ETSI]\[1])



因此：



| 目的                                        | 較合理指標                                                           |

| ----------------------------------------- | --------------------------------------------------------------- |

| 初始同步 / cell search / rough beam discovery | SS-RSRP                                                         |

| data scheduling / link adaptation         | SINR、CQI、BLER prediction                                        |

| 高速 Doppler tracking                       | phase stability、LOS probability、QCL relation、TRS/CSI-RS quality |

| handover / beam switch stability          | filtered RSRP/SINR + hysteresis                                 |



所以「RSRP 最強」不一定是 Doppler 最準；「SINR 最好」也不一定是 Doppler 最準。

Doppler 最準通常來自：\*\*LOS / earliest path / phase-continuous / QCL-consistent 的 tracking RS\*\*。



\---



\## 5. 3GPP 裡不是定義一張「Doppler mapping table」，而是透過 RS / CRI / SSBRI / TCI / QCL 管理



這點你抓得很準。NR 標準裡比較接近的結構是：



\* SSB index / SSBRI

\* CSI-RS resource / CRI

\* L1-RSRP / L1-SINR report quantity

\* TCI state

\* QCL relation

\* TRS / CSI-RS / DMRS / PTRS tracking



3GPP TS 38.214 允許 UE 報告 CRI、SSBRI、L1-RSRP、L1-SINR 等 beam/resource 相關資訊；例如 `ssb-Index-RSRP` 對應 SSBRI，`cri-RSRP` 對應 CRI。(\[ETSI]\[2])



更關鍵的是 QCL。38.214 的 QCL types 明確包含 Doppler shift / Doppler spread / average delay / delay spread / spatial Rx parameter：



\[

\\text{QCL-TypeA}={\\text{Doppler shift, Doppler spread, average delay, delay spread}}

]



\[

\\text{QCL-TypeB}={\\text{Doppler shift, Doppler spread}}

]



\[

\\text{QCL-TypeC}={\\text{Doppler shift, average delay}}

]



\[

\\text{QCL-TypeD}={\\text{Spatial Rx parameter}}

]



這表示 Doppler tracking 應該跟 \*\*QCL source RS / TCI state\*\* 連動，而不是只跟「beam index」連動。(\[ETSI]\[2])



\---



\## 6. 「不同 beam 的原生頻率」這個說法要修正



同一個 cell、同一個 carrier、同一個 BWP 裡，不同 SSB/CSI-RS beam 通常不是「原生頻率不同」。它們是：



\* 不同 spatial direction；

\* 不同 SSB index 或 CSI-RS resource；

\* 不同 TCI state；

\* 不同 QCL source；

\* 可能有不同 delay / Doppler / spatial Rx assumption；

\* 可能在不同 time occasion 被量測。



真正需要記的是：



\[

f\_c,\\ \\text{SCS},\\ \\text{BWP},\\ \\text{RS type},\\ \\text{RS resource ID},\\ \\text{TCI/QCL source}

]



不是「beam 自己有一個 native frequency」。

只有在 carrier aggregation、inter-frequency、FDD UL/DL、或 wideband beam squint 實作校正時，才需要處理不同 frequency scaling。



\---



\## 7. 修正版 TDD beam Doppler mapping table



比較合理的 internal table 應該長這樣：



| 欄位                        | 意義                                      |

| ------------------------- | --------------------------------------- |

| Cell ID / PCI             | 哪個 cell                                 |

| CC / BWP / SCS / (f\_c)    | 頻率基準，Doppler scaling 需要                 |

| RS type                   | SSB / CSI-RS / TRS / DMRS / PTRS        |

| RS ID                     | SSBRI 或 CRI                             |

| TCI state                 | 對應 beam / reference signal relation     |

| QCL source RS             | Doppler 是否可從哪個 RS 繼承                    |

| Rx panel / Rx beam        | UE 端實際接收方向                              |

| measurement time          | SFN / slot / symbol / RS occasion       |

| L1-RSRP                   | 訊號強度                                    |

| L1-SINR                   | 含干擾後品質                                  |

| delay / first path metric | 判斷 LOS / NLOS                           |

| raw CFO estimate          | 原始量到的頻偏                                 |

| common CFO estimate       | oscillator/common error                 |

| Doppler candidate         | raw CFO 扣掉 common CFO 後的 path Doppler   |

| Doppler spread            | 多路徑展寬                                   |

| confidence                | phase stability、SINR、LOS probability 綜合 |

| filtered Doppler          | 平滑後結果                                   |

| UL precomp value          | TDD 反向補償值，符號依實作 convention              |

| validity / age            | 是否過期、是否可用                               |



重點是：\*\*table 裡的 Doppler 不應該是 raw per-beam CFO，而應該是經過 common CFO separation、QCL consistency check、time filtering 後的 Doppler candidate。\*\*



\---



\## 8. 避免 beam 切換造成 Doppler offset 上下跳動的方法



你說的「每一 frame 取當下 RSRP 最強或 SINR 最好 beam，Doppler offset 會上下跳」完全正確。穩定做法應該是：



\### Step 1：先估 common CFO



用 serving beam / TRS / DMRS / PTRS 估一個 common frequency offset：



\[

\\hat f\_{\\text{common}}(t)

]



\### Step 2：每個 beam 只提供 observation



第 (i) 個 beam 的量測：



\[

y\_i(t)=\\hat f\_{\\text{raw},i}(t)-\\hat f\_{\\text{common}}(t)

]



這才比較接近 path-specific Doppler。



\### Step 3：轉成 normalized Doppler



\[

\\nu\_i(t)=\\frac{y\_i(t)}{f\_c}

]



若是 FDD / CA / inter-frequency，要先用 (f\_c) normalize，不然不同 carrier 的 Hz offset 不能直接比。



\### Step 4：用加權融合，不是硬切



\[

\\hat f\_D(t)

===========



\\frac{\\sum\_i w\_i(t)y\_i(t)}{\\sum\_i w\_i(t)}

]



其中權重可以用：



\[

w\_i = g(\\text{SINR},\\ \\text{phase stability},\\ \\text{LOS probability},\\ \\text{QCL match},\\ \\text{age})

]



不是單純：



\[

w\_i = \\arg\\max \\text{RSRP}

]



也不是單純：



\[

w\_i = \\arg\\max \\text{SINR}

]



\### Step 5：加 hysteresis / Kalman filter



beam 可以切，但 Doppler track 不應該瞬間跳。應維護一條 global Doppler state：



\[

x(t)=

\[

f\_D,\\ \\dot f\_D,\\ f\_{\\text{common}},\\ \\dot f\_{\\text{common}}

]

]



用 Kalman filter / alpha-beta filter / robust median 追蹤。Beam switch 時，新 beam 的 observation 只能更新狀態，不應直接覆蓋狀態。



\---



\## 9. 最終結論



你最後那段應該改成：



> 在 TDD NR multi-beam 場景中，UE/gNB 不應把 Doppler offset 簡化成「每個 beam 一個固定 offset，切到哪個 beam 就直接套用」。較正確的設計是以 SSB/CSI-RS/TRS/DMRS/PTRS 等 reference signal 為量測來源，透過 CRI/SSBRI、TCI state、QCL relation 建立 Doppler tracking context。RSRP 可用於粗略 beam discovery，SINR/CQI 更接近 scheduling 品質，但 Doppler 估測最重視的是 phase continuity、LOS/earliest path、QCL consistency 與 reference signal 的 tracking quality。為避免最佳 beam 在 RSRP/SINR 排名變化時造成 Doppler offset 跳動，應先扣除 common CFO，再將各 beam 的 residual Doppler normalize 到 carrier frequency，最後用 weighted filtering / hysteresis / Kalman tracking 產生一條連續的 Doppler trajectory。TDD 下 UL 預補償可利用同頻 reciprocity，但仍需注意 oscillator offset、RF chain 差異與 UL DMRS/SRS 回授；FDD 則需對 Doppler component 按 UL/DL carrier frequency 做比例換算。



\[1]: https://www.etsi.org/deliver/etsi\_ts/138200\_138299/138215/17.03.00\_60/ts\_138215v170300p.pdf "TS 138 215 - V17.3.0 - 5G; NR; Physical layer measurements  (3GPP TS 38.215 version 17.3.0 Release 17)"

\[2]: https://www.etsi.org/deliver/etsi\_ts/138200\_138299/138214/19.03.00\_60/ts\_138214v190300p.pdf "TS 138 214 - V19.3.0 - 5G; NR; Physical layer procedures for data  (3GPP TS 38.214 version 19.3.0 Release 19)"




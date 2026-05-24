# 車用通訊系統報告  
## Automotive Networking

## 1. 前言

隨著車輛電子化程度越來越高，現代汽車已經不再只是由機械結構組成，而是結合了大量的電子控制單元，也就是 ECU。這些 ECU 分別負責引擎控制、變速箱控制、煞車系統、車身穩定系統、空調、車窗、座椅、影音娛樂系統與先進駕駛輔助系統等功能。

早期車輛中的電子系統較少，因此可以使用傳統的點對點接線方式，也就是每一個感測器或開關直接連接到需要使用該訊號的控制單元。然而，當車上的電子系統越來越多時，這種方式會造成線束數量急遽增加，使車輛重量、成本與組裝難度都大幅提高。因此，車用通訊系統便成為現代汽車不可或缺的基礎技術。

車用通訊系統的主要目的，是讓不同 ECU 能夠透過共用的資料匯流排交換資訊。如此一來，同一個感測器產生的訊號就可以被多個系統共同使用，不需要為每個系統都重新配置一條獨立訊號線。

## 2. 車用網路的必要性

在汽車中，許多訊號並不是只給單一系統使用。例如車速資訊可能同時被 ESP、引擎控制系統、變速箱控制系統、儀表板、音響系統與導航系統使用。如果每一個系統都需要各自獨立取得車速訊號，車內的線路會變得非常複雜。

透過車用網路，車速可以先由某一個控制單元計算出來，再透過 CAN Bus 或其他通訊網路傳送給需要使用的控制單元。這樣不僅能減少線束，也能提升資料共享效率。

車用網路的優點包含降低線材與接頭數量、減少車體重量、降低成本、提升可靠度、簡化車輛組裝流程，並且讓跨系統功能更容易實現。教材中也提到，序列式 Bus system 的出現，就是為了解決傳統訊號線數量過多的問題。:contentReference[oaicite:0]{index=0}

## 3. 車輛電子系統的功能區域

從電子與電氣系統的角度來看，車輛通常可以分成四大功能區域，分別是 Drivetrain、Chassis、Interior 與 Telematics。

Drivetrain 主要與動力系統有關，例如引擎管理系統、變速箱控制與油電混合系統。這類系統通常需要即時且可靠的通訊，因為訊號延遲可能會影響引擎輸出或換檔控制。

Chassis 則包含底盤與車輛動態控制，例如 ABS、ESP、懸吊控制與轉向系統。這些系統與行車安全直接相關，因此對 Real-time capability 與 Fault tolerance 的要求很高。

Interior 主要包含車身與舒適性功能，例如車窗、座椅、後視鏡、空調、雨刷與燈光。這些功能通常不需要非常高的資料速率，因此常使用 Low-Speed CAN 或 LIN。

Telematics 與 Infotainment 則包含導航、音響、電話、藍牙、顯示器與影音娛樂系統。這些應用可能需要傳輸大量音訊或影像資料，因此會使用 MOST 或 Automotive Ethernet 等高速通訊技術。

## 4. Network Topology

Network topology 是指網路中各個節點之間的連接方式。不同的拓樸會影響系統成本、可靠度、擴充性與故障容忍能力。

在車用網路中，常見的拓樸包含 Bus topology、Star topology、Ring topology、Mesh topology 與 Hybrid topology。

## 5. Bus Topology

Bus topology 是車用網路中非常常見的架構。所有節點都連接在同一條主要通訊線上，資料會在 Bus 上傳送，所有節點都可以接收到訊息，再依照訊息內容判斷是否需要處理。

Bus topology 的優點是架構簡單、成本低、線材少，而且容易增加新的節點。CAN 與 LIN 都常使用 Bus topology。

不過，Bus topology 也有缺點。如果某一個節點故障，其他節點通常仍可繼續通訊；但如果主 Bus 線路斷裂，整個網路可能會失效。因此，在安全性要求較高的系統中，單純 Bus topology 可能不足以滿足需求。

## 6. Star Topology

Star topology 是所有節點都連接到中央節點，例如 Hub 或 Gateway。資料交換會經過中央節點進行轉送。

Star topology 的優點是容易管理，也容易判斷是哪一條連接線或哪一個節點發生問題。如果單一節點或單一連接線故障，其他節點仍可繼續運作。

但是 Star topology 最大的缺點是中央節點非常重要。如果中央節點故障，整個網路可能會停止運作。因此，在安全關鍵系統中，中央節點通常需要冗餘設計，以避免單點故障。

## 7. Ring Topology

Ring topology 是每個節點都與兩個鄰近節點相連，形成一個封閉環狀結構。資料會沿著環狀方向依序傳送。

在 Single ring 中，資料通常朝單一方向傳輸。如果其中一個節點或一段連線故障，資料傳輸可能會中斷。為了提升可靠度，也可以使用 Double ring，使資料能夠雙向傳輸。如此一來，即使某一段連線故障，系統仍可能透過另一個方向完成通訊。

MOST Bus 就常與 Ring topology 有關，特別是在車用影音娛樂系統中。

## 8. Mesh Topology

Mesh topology 是指節點之間具有多條連接路徑。在 Fully meshed network 中，每個節點都與其他所有節點相連。

Mesh topology 的最大優點是可靠度高，因為當某條路徑故障時，資料仍可透過其他路徑傳送。然而，這種架構需要大量連線，因此成本高、設計複雜，通常不適合一般車用低成本系統。

## 9. Hybrid Topology

Hybrid topology 是將多種拓樸結合在一起。例如 Star-bus topology 是將多個 Star network 的中心節點再透過 Bus 連接起來；Star-ring topology 則是將多個 Star network 的中心節點以 Ring 形式連接。

現代車輛通常不會只使用單一拓樸，而是依照不同功能區域的需求，混合使用多種拓樸與多種通訊協定。

## 10. Addressing Method

在網路中，訊息必須能夠被正確接收與判斷，因此需要定址方法。常見的定址方式包含 Subscriber-oriented addressing、Message-oriented addressing 與 Transmission-oriented addressing。

Subscriber-oriented addressing 是以接收端節點為目標。訊息中會包含目的地位址，只有符合該位址的接收端會處理訊息。Ethernet 就是常見例子。

Message-oriented addressing 則不是指定接收端，而是替訊息本身設定 Identifier。每個節點根據 Identifier 判斷是否需要接收與處理該訊息。CAN Bus 就是典型的 Message-oriented system。這種方法很適合車用網路，因為同一筆資料可能會被多個 ECU 使用。

Transmission-oriented addressing 則是根據傳輸時間或固定時間位置來辨識訊息。這種方式常與 Time-triggered communication 搭配，用於需要高度確定性的系統。

## 11. Bus Access Method

Bus access method 是指節點如何取得傳輸資料的權利。若多個節點同時想要傳送資料，就可能發生 Collision，因此必須有機制決定誰可以先傳送。

Bus access method 大致可分為 Predictable method 與 Random method。

Predictable method 會在通訊前就先規劃好每個節點的傳輸時間，因此可以避免碰撞。TDMA 就是這類方法，每個節點都有固定 Time slot，只能在自己的時間窗內傳送資料。

Random method 則是節點在認為 Bus 空閒時就嘗試傳送。這種方式比較彈性，但可能發生碰撞，因此需要 Arbitration 或 Collision handling 機制。CAN Bus 就屬於這種事件驅動且具備仲裁能力的通訊系統。

## 12. Master-Slave 與 Multimaster

Master-Slave 架構中，網路中有一個 Master 負責控制通訊流程。Slave 不能主動任意傳送資料，通常必須等 Master 詢問後才回應。LIN Bus 就是典型的 Master-Slave 通訊方式。

Master-Slave 的好處是架構簡單、成本低，而且容易控制通訊時序。缺點是 Master 很重要，如果 Master 故障，整個網路可能無法正常運作。

Multimaster 則是多個節點都可以主動發起傳輸。CAN Bus 就是 Multimaster 架構。這種方式的優點是彈性高，而且沒有單一 Master 控制整個通訊系統，因此系統可用性較高。不過，因為多個節點可能同時傳送資料，所以必須具備優先權判斷與 Arbitration 機制。

## 13. OSI Reference Model

OSI Reference Model 是用來描述網路通訊架構的模型。完整 OSI 模型包含七層，分別是 Physical Layer、Data Link Layer、Network Layer、Transport Layer、Session Layer、Presentation Layer 與 Application Layer。

不過在車用通訊中，通常會簡化成三個主要層級：Physical Layer、Communication Layer 與 Application Layer。

Physical Layer 負責實際訊號傳輸，例如電壓準位、線材、光纖、無線電波與資料速率。Communication Layer 則負責訊息格式、Bus access、Addressing、Error detection 與 Synchronization。Application Layer 則是實際處理車輛功能的應用程式，例如感測器資料、控制命令與診斷資訊。

## 14. Event-Driven Communication

Event-driven communication 是指當事件發生時才傳送訊息。例如駕駛按下空調按鈕、開啟方向燈、切換雨刷，或某個感測器數值變化時，對應的 ECU 才會將訊息送到 Bus 上。

這種方式的優點是 Bus 使用效率高，因為只有真正需要傳送的事件才會佔用通訊資源。此外，它對非同步事件反應快，適合大多數車身控制與一般控制應用。

但 Event-driven communication 的缺點是時間不完全可預測。如果同一時間有許多節點都想傳送資料，訊息可能會被延遲。當 Bus loading 過高時，某些低優先權訊息甚至可能無法即時傳送。因此，這種方式不一定適合對時間要求非常嚴格的 Safety-critical system。

## 15. Time-Triggered Communication

Time-triggered communication 是指所有訊息都依照事先規劃好的時間表傳送。每個節點都被分配固定的 Time slot，只能在自己的時間窗內傳送資料。

這種方式的最大優點是 Deterministic，也就是通訊時間可以被預測與驗證。對於 Brake-by-wire、Steer-by-wire 等 Safety-critical system 而言，訊息是否能在正確時間內送達非常重要，因此 Time-triggered communication 比 Event-driven communication 更適合這類應用。

不過，Time-triggered communication 的缺點是彈性較低。因為所有傳輸時間都必須事先規劃，所以系統擴充或修改時，需要重新檢查整體通訊排程。此外，所有節點都必須有精準同步的時鐘，否則 Time slot 可能會錯位。

## 16. Real-Time Capability

Real-time capability 是車用通訊非常重要的指標。Real-time system 並不是單純代表速度很快，而是代表系統能在規定時間內完成反應。

Soft real-time 是指系統大部分時間都能在規定時間內完成，如果偶爾延遲，通常不會造成嚴重後果。例如影音播放偶爾延遲，可能只會造成畫面或聲音不順。

Hard real-time 則是指時間限制必須嚴格遵守。一旦超過時間，結果就可能失去意義，甚至造成危險。例如 ABS 必須在車輪即將鎖死時快速反應；如果通訊或控制延遲過久，煞車壓力無法及時調整，就可能導致車輪鎖死。

因此，Drivetrain 與 Chassis 系統通常對 Real-time capability 有較高要求，而 Interior 或 Infotainment 系統的時間要求則相對較低。

## 17. 車用 Bus System 分類

車用 Bus system 可依照傳輸速率與應用需求分成不同等級。

Class A 是低速通訊，資料率約在 10 kbps 以下，主要用於簡單感測器與致動器，代表協定是 LIN。

Class B 是中速通訊，資料率可到 125 kbps，常用於車身舒適功能，例如車窗、座椅、燈光與空調，代表協定是 Low-Speed CAN。

Class C 是高速通訊，資料率可到 1 Mbps，適合動力系統與底盤控制，例如引擎、變速箱、ABS 與 ESP，代表協定是 High-Speed CAN。

Class C+ 是更高速且具備即時性的通訊，資料率可到約 10 Mbps，代表協定是 FlexRay。

Class D 則是超過 10 Mbps 的高速多媒體通訊，常用於音訊與影像傳輸，代表協定是 MOST。

## 18. CAN Bus

CAN 的全名是 Controller Area Network，是目前車用系統中最常見的通訊協定之一。CAN 最早由 Bosch 發展，主要目的是讓車內 ECU 能夠用可靠且低成本的方式進行資料交換。

CAN 採用 Multimaster 架構，也就是每個節點都可以主動傳送資料。CAN 也是 Message-oriented system，訊息中不是指定某個接收者，而是使用 Identifier 表示訊息的種類與優先權。

CAN 的一個重要特點是 Arbitration。當多個節點同時想要傳送資料時，CAN 可以根據 Identifier 的優先權決定哪個訊息先傳送。高優先權訊息可以繼續傳送，低優先權訊息則會等待 Bus 空閒後再傳。這使 CAN 很適合用在需要可靠反應的車用控制系統中。

## 19. CAN-C 與 CAN-B

CAN-C 通常指 High-Speed CAN，傳輸速率最高可到 1 Mbps，主要用於 Drivetrain 與 Chassis，例如引擎控制、變速箱控制、ABS、ESP 與 ACC。這些系統需要較快的反應時間，也需要較高的通訊可靠度。

CAN-B 通常指 Low-Speed CAN，傳輸速率最高約 125 kbps，主要用於 Comfort 與 Interior 系統，例如車門模組、空調、座椅、燈光與車窗。這些功能對速度要求較低，因此可以使用成本較低的通訊方式。

簡單來說，CAN-C 偏向安全與即時控制，CAN-B 偏向車身舒適功能。

## 20. LIN Bus

LIN 的全名是 Local Interconnect Network，是一種低成本、低速率的車用通訊協定。LIN 通常用於不需要高速傳輸的簡單裝置，例如車窗馬達、後視鏡調整、座椅控制、雨刷與車內照明。

LIN 採用 Master-Slave 架構。通常由一個 Master 控制整個 LIN network，Slave 節點只有在被 Master 詢問時才回應。這種方式讓 LIN 的硬體與軟體設計都相對簡單，因此成本低。

LIN 的資料速率通常最高約 20 kbps。雖然速度不快，但對於簡單致動器與感測器來說已經足夠。因此，LIN 常被視為 CAN 的低成本延伸，用來連接不需要直接接上 CAN Bus 的簡單設備。

## 21. FlexRay

FlexRay 是一種為高安全性與高即時性應用設計的車用通訊協定。它的資料速率通常可達 10 Mbps，遠高於傳統 CAN。

FlexRay 的重要特色是支援 Time-triggered communication，因此能夠提供 Deterministic transmission。每個節點可以依照事先規劃好的時間表傳送資料，避免因 Bus collision 造成不可預測延遲。

此外，FlexRay 也支援冗餘通道，可提升 Fault tolerance。這讓 FlexRay 適合用於 Brake-by-wire、Steer-by-wire、主動懸吊與其他安全關鍵系統。

不過，FlexRay 的成本與複雜度較高，因此並不是所有車輛都會大量使用。近年來，部分原本 FlexRay 的應用也逐漸被 Automotive Ethernet 與其他新架構取代。

## 22. MOST Bus

MOST 的全名是 Media Oriented Systems Transport，主要用於車用多媒體與 Infotainment 系統。MOST 可以使用光纖或電氣傳輸媒介，常見拓樸為 Ring topology。

MOST 的設計目標不是一般控制訊號，而是高品質音訊與影像資料傳輸。例如車上的音響主機、CD/DVD 播放器、導航系統、顯示器與擴大機，都可能透過 MOST Bus 傳送資料。

教材中提到，CD 品質音訊需要穩定且同步的資料傳輸。MOST 具備同步傳輸能力，因此適合用於音訊串流。對比 CAN 或 LIN，MOST 更適合大量且連續的影音資料，而不是低速控制訊號。

## 23. Bluetooth

Bluetooth 是短距離無線通訊技術，在車用系統中主要用於手機與車機之間的連接。例如免持通話、音樂串流、聯絡人同步與部分車輛設定功能。

Bluetooth 的優點是使用方便，不需要實體線材，適合用於乘客裝置與車輛 Infotainment system 之間的連接。然而，Bluetooth 並不適合用於安全關鍵控制，例如煞車、轉向或引擎控制，因為這類功能需要更高的可靠度與即時性。

## 24. Automotive Ethernet

Automotive Ethernet 是近年車用通訊中非常重要的技術。隨著 ADAS、自動駕駛、車載攝影機、Radar、LiDAR 與高解析度感測器增加，傳統 CAN、LIN 或 FlexRay 的頻寬已經逐漸不足。

Automotive Ethernet 的優點是頻寬高、可擴充性強，並且能使用 Switch 建立分層或星狀網路架構。相較於傳統 Ethernet，Automotive Ethernet 針對車用環境進行調整，例如降低線材重量、提升抗干擾能力，並支援車用可靠度需求。

在未來車輛中，Automotive Ethernet 常被用於連接 Camera、Radar、LiDAR、Domain Controller、Central Computer 與 Infotainment system。它也是 Software-defined vehicle 與 Zonal architecture 的重要基礎。

## 25. Gateway

由於車內會同時存在多種不同 Bus system，例如 CAN、LIN、MOST、FlexRay 與 Ethernet，因此不同網路之間需要 Gateway 進行資料轉換。

Gateway 可以理解成翻譯器。它會接收某一個網路上的資料，轉換成另一個網路可以理解的格式，再轉送出去。例如車速資訊可能先在 CAN-C 上傳輸，之後透過 Gateway 送到 Instrument Cluster CAN、Comfort CAN 或 Infotainment network。

Gateway 架構可分為 Central gateway 與 Distributed gateway。Central gateway 是所有 Bus 都連接到同一個中央 Gateway，方便集中管理。Distributed gateway 則是在不同區域放置多個 Gateway，由各 Gateway 負責局部網路間轉換。

## 26. 實例：方向燈訊號傳輸

當駕駛操作方向燈撥桿時，方向燈開關的訊號會先傳送到 Steering Column Control Unit。該控制單元判斷駕駛要左轉或右轉後，會將訊息送到 Comfort CAN。

接著，車身電源控制單元接收此訊息，並控制對應方向的前後方向燈亮起。同時，該訊息也會透過 Gateway 傳送到 Instrument Cluster CAN，讓儀表板上的方向燈指示燈同步閃爍。

如果車輛有拖車連接裝置，Trailer Recognition Control Unit 也可以透過 Comfort CAN 接收方向燈訊息，並控制拖車上的方向燈。這個例子說明了同一個駕駛操作事件，可以透過車用網路同時影響多個系統。

## 27. 實例：雨刷控制

雨刷控制也是 CAN 與 LIN 搭配使用的典型例子。當駕駛選擇雨刷段位時，訊號會先送到 Steering Column Control Unit。該控制單元將雨刷段位資訊送到 Comfort CAN。

接著，車身控制單元接收此訊息，並透過 LIN Bus 對雨刷馬達下達控制命令。在這個例子中，車身控制單元相當於 CAN 與 LIN 之間的 Gateway。

這種設計的好處是，雨刷馬達這類簡單致動器不需要直接連接到成本較高的 CAN Bus，而是透過較低成本的 LIN 進行控制。

## 28. 實例：Adaptive Cruise Control

ACC，也就是 Adaptive Cruise Control，是典型的跨系統功能。它需要 Radar sensor 偵測前方車輛距離，並與 Engine Management、ESP、Transmission Control 等系統協同運作。

當 ACC 判斷與前車距離過近時，系統可能會要求引擎降低扭力、要求變速箱調整檔位，或要求煞車系統介入。這些動作都需要不同 ECU 之間快速且可靠地交換資料。

這個例子可以看出，現代汽車的功能已經不是單一 ECU 可以完成，而是多個系統透過車用網路共同協作的結果。

## 29. 實例：多媒體系統

在高階車輛中，Infotainment system 可能包含 Head unit、Radio tuner、Amplifier、Display、Speakers 與 Control element。當使用者選擇收聽某個電台時，Head unit 會控制 Radio tuner 選台，並透過 MOST Bus 建立音訊通道，將聲音送到 Amplifier，再由喇叭播放。

同時，車速資訊也可能透過 CAN/MOST Gateway 傳送到 Amplifier。Amplifier 可以根據車速調整音量，讓車速變快、車內噪音變大時，自動提高音量。這就是車用網路支援跨系統功能的例子。

## 30. 各通訊協定比較

| 通訊協定 | 主要用途 | 傳輸速率 | 控制方式 | 典型應用 |
|---|---|---:|---|---|
| LIN | 低成本感測器與致動器 | 約 20 kbps | Master-Slave | 車窗、後視鏡、雨刷 |
| CAN-B | 車身與舒適功能 | 約 125 kbps | Event-driven | 空調、燈光、座椅 |
| CAN-C | 動力與底盤控制 | 最高約 1 Mbps | Event-driven | 引擎、ABS、ESP |
| FlexRay | 安全關鍵即時控制 | 約 10 Mbps | Time-triggered | Brake-by-wire、Steer-by-wire |
| MOST | 多媒體影音傳輸 | 約 25 Mbps | Synchronous | 音響、導航、影片 |
| Bluetooth | 短距離無線連接 | 約數 Mbps | Wireless | 手機連接、免持通話 |
| Automotive Ethernet | 高頻寬車用骨幹網路 | 100 Mbps 以上 | Switched network | ADAS、自動駕駛、Camera |

## 31. 未來發展趨勢

未來車輛的電子架構正從傳統分散式 ECU 架構，逐漸走向 Domain architecture 與 Zonal architecture。

在傳統架構中，每個功能都有各自的 ECU，因此車內可能有數十個甚至上百個 ECU。這會造成線束複雜、成本提高，也讓軟體更新與系統整合變得困難。

Domain architecture 會將功能相近的系統整合到 Domain Controller，例如 Powertrain domain、Chassis domain、Body domain 與 Infotainment domain。Zonal architecture 則更進一步依照車輛實體位置分區，例如前左區、前右區、後左區、後右區，讓線束更短、更容易管理。

在這些新架構中，Automotive Ethernet 扮演非常重要的角色。因為它能提供高頻寬、低延遲與良好擴充性，適合連接大量感測器、控制器與中央運算平台。

此外，Software-defined vehicle 也是未來趨勢。車輛功能將越來越依賴軟體更新，因此通訊網路不只是傳輸資料的工具，也會成為整車電子電氣架構的核心。

## 32. 結論

車用通訊系統是現代汽車電子化與智慧化的基礎。由於車內 ECU 數量不斷增加，傳統點對點接線已經無法滿足成本、重量、可靠度與功能整合的需求。

不同的車用通訊協定各有適合的應用場景。LIN 適合低成本與低速控制，CAN 適合一般車身、動力與底盤控制，FlexRay 適合安全關鍵與即時系統，MOST 適合影音多媒體傳輸，Bluetooth 適合短距離無線連接，而 Automotive Ethernet 則是未來高頻寬車用網路的重要方向。

整體來說，車用網路讓不同系統能夠共享資訊並協同運作，使現代車輛能夠實現更高的安全性、舒適性、智慧化與自動化功能。
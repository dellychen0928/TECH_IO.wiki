# $\color{blue}{\textsf{車載乙太網（Automotive Ethernet）是什麼？}}$ 
Automotive Ethernet是指在汽車中使用Ethernet技術的網絡。它的發展主要受益於汽車對更多數據和連接性的需求，以支持例如<code style="color : cyan">自動駕駛</code>，<code style="color : cyan">車輛互聯</code>，<code style="color : cyan">娛樂系統</code>等先進的車輛功能。其<code style="color : cyan">高頻寬</code>，<code style="color : cyan">低延遲</code>，<code style="color : cyan">可擴展性</code>多項優勢，使Automotive Ethernet成為支持複雜系統的理想選擇，也讓不同的汽車子系統（如感應器、攝像頭、控制單元）能夠更有效地共享信息。
# $\color{blue}{\textsf{車載乙太網的主要技術}}$ 
Automotive Ethernet目前主要透過以下技術的整合來實現高效的汽車網絡通信，進而讓Automotive Ethernet在有效因應不斷增長的汽車數據需求的同時，也能確保高效的通信和系統可靠性

### <code style="color : cyan">Ethernet通信技術</code>
基於Ethernet標準 (802.3)，Automotive Ethernet使用高速乙太網（High-Speed Ethernet）技術來實現高頻寬和低延遲的數據傳輸。這包括了速度達到1 Gbps或更高的Ethernet連接。
### <code style="color : cyan">Audio Video Bridging (AVB)</code>
AVB是一種乙太網標準 (802.1)，它用來支持音頻和視頻數據的實時傳輸。在汽車中，這種技術可以用於音響系統和娛樂系統，確保高質量的音頻和視頻傳輸。
### <code style="color : cyan">Time-Sensitive Networking (TSN)</code>
TSN是一組標準，強化了AVB，用來實現在乙太網上的實時通信。它確保數據傳輸的可預測性和低延遲，這在汽車應用上來說，尤其是對於自動駕駛和其他安全敏感的應用至關重要。
TSN是原IEEE AVB工作小組更改名稱。
### <code style="color : cyan">Power over Ethernet (PoE)</code>
PoE技術允許在乙太網電纜上同時傳輸數據和電源。在汽車中，這可以簡化設備的連接和供電，減少線纜的複雜性。

# $\color{blue}{\textsf{車載乙太網的用途？}}$ 
### <code style="color : cyan">應用一：汽車控制</code>
現行的汽車控制系統非常複雜，主要由四個主流的匯流排構成，<code style="color : cyan">LIN</code>，<code style="color : cyan">CAN</code>，<code style="color : cyan">FlexRay</code>，<code style="color : cyan">MOST</code>這四個技術存在已久，各自有不同的應用範圍，不同系統採用不同的匯流排且涉及到相當複雜的佈線。汽車日趨朝向自動駕駛發展，為了達到這目標，汽車上的設計以及感知器會日趨複雜，連接的設備也愈來愈多，AVB/TSN 的技術可以區分時間敏感度以及優先層級的資料，降低延遲以及時間同步等優點，系統就能輕易且正確傳送從感測器到到影音串流各種不同類型的資料，進而提供可靠性以及可預測性的高速網路系統。
> ![automotive ethernet backbone](https://private-user-images.githubusercontent.com/87518620/442053841-6b65365d-2457-43e1-b0dd-cffcb45be268.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDcwMzE1MTksIm5iZiI6MTc0NzAzMTIxOSwicGF0aCI6Ii84NzUxODYyMC80NDIwNTM4NDEtNmI2NTM2NWQtMjQ1Ny00M2UxLWIwZGQtY2ZmY2I0NWJlMjY4LmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA1MTIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNTEyVDA2MjY1OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWEzODUzZDJlOTEzZjkzYTJjNDU3NjBjMDcxZmYwZmM1NmY5MzJmNzM2NTBjMjU5NTRlMTFmMWY2OWEwZjQwZTUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.xl5BtgA-UOZQqzwP_7skfKGjg8Lsw2t9CpqO4B6Iy7Q)
<br>**乙太網路接入車載系統**</br>
### <code style="color : cyan">應用二：工業應用</code>
工業應用範圍從機器控制、醫療保健到機器人，每個領域都需要搭配很多的感測器，連接的節點愈多想要每個感測器跟控制器的無縫連接就愈困難，工業自動化中，精准的時間是關鍵要素，傳統的乙太網路並無法保證網路延遲範圍，使得一些對於可靠性跟安全性要求更高的環境，可能要切割成不同的網路區域提供較單純的環境，造成效率低落以及花更多的成本來改善或建置網路環境。透過TSN的網路環境，在傳統乙太網路上加入了即時性的控管，對網路流量進行優先排序，提供保證延遲範圍，以便對時間較敏感的資料可以在正確的時間傳到正確的目標端。
> ![AI Robot Ethernet ](https://private-user-images.githubusercontent.com/87518620/442095096-2db974b9-5014-481b-8a2f-52e1b7b2fa24.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDcwMzE1MTksIm5iZiI6MTc0NzAzMTIxOSwicGF0aCI6Ii84NzUxODYyMC80NDIwOTUwOTYtMmRiOTc0YjktNTAxNC00ODFiLThhMmYtNTJlMWI3YjJmYTI0LmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA1MTIlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNTEyVDA2MjY1OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTk1ZTkyZjA2NTQxZGEzN2M2MTk3ODM3YTlmNmE5NzNhNjVkYzgzZTRmOTkzMWU2NGVlMTk1NDZiNjViMzg4NzUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.shCVyxIS4s66eZkMcYqq7MCQYpv69Z6Fg9X73EgrLdc)
<br>**乙太網路接入人形機器人系統**</br>

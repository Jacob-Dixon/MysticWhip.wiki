##Audio Controller

Why a dedicated audio controller? Because audio processing directly on our MCU would take up too many cycles. We will need to be using those cycles to run other critical parts of the product such as the accelerometer or EL wire driver. Both of these options below allow the MCU to simply send a serial command to the Audio controllers and its ASIC takes care of the process of playing an audio file.
Details about the research portion of this component in the project will be found here.

* First Choice - 4D systems SOMO-II embedded audio controller*

* Backup Plan - Spark Fun Audio-Sound Breakout WTV020SD*

####Comparison Table
| SOMO-II | Sparkfun Chip |
| --------- | ---------- |
| Smaller Footprint | Cheaper (by $5) |
| Easy to obtain compatable SD card | More Reference Code available |
| Native.mp3 support |   |
| Supports 5v power and signaling |   |
| Supports feedback to micro controller |   |

####Detailed specification table
| Product ID | Manufacturer | Storage Medium | Price($) | File Format(s) | Operating Voltage Range (V) | Largest supported Speaker | Datasheet |
| ---------- |  ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
| SOMO-II | 4D Systems | microSD | 25.00 | .mp3 | 3.3-5.0 | 3W 4Ω @5v | [http://www.4dsystems.com.au/productpages/SOMO-II/downloads/SOMO-II_datasheet_R_1_1.pdf Link] |
| WTV020SD | Spark Fun | microSD | 20.00 | .ad4 | 2.7-3.5 | 0.5W 8Ω @ 3.3v | [http://dlnmh9ip6v2uc.cloudfront.net/datasheets/Widgets/WTV020SD.pdf Link] |

##Speaker
I have chosen to use a thin, rectangular speaker because it must fit in the handle of the whip, and then end of the whip will be occupied by the charging port and battery. I have three options for speakers, and they are dependent on which audio controller is used. 

####Speaker Comparison Table
||Product ID||Price($)||Freq. Range(Hz)||Impedance(Ω)||Power(W)||Sound Pressure(dBA)||Dimensions L/W/H(mm)||Datasheet||
||AS04008CO-R||5.40||200 - 20k||8||2||83||40/20/5.8||[http://www.mouser.com/ds/2/334/AS02508CO-2-R-17751.pdf Link]||
||AS04004PO-WR-R||7.58||200 - 20k||4||2||87||40/28.4/13||[http://www.mouser.com/ds/2/334/AS04004PO-2-WR-R-64991.pdf Link]||
||AS02508CO-2-R||4.30||900 - 20k||8||0.5||82||24.9/14.9/5||[http://www.mouser.com/ds/2/334/AS02508CO-2-R-17751.pdf Link]||


##Audio Flowchart
![](http://i.imgur.com/SHkG6EA.png)
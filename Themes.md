## Info
Themes location: `minecraft dir/themes/Name of Theme/Name of Theme.theme.css`

Find themes in GitHub by tag: [#yokaiLauncher-theme](https://github.com/topics/yokaiLauncher-theme)

! Themes inherits default theme: [default.qss](https://github.com/OneGameKoTT/yokaiLauncher/blob/master/assets/default.qss) !

To use resources in theme folder, use `path:`, for example: `background: url("path:assets/back.jpg")`

! background-size not supported, but you can use `background-covered` !! this attribute set only main background !! example: `background-covered: "path:assets/back.png"`
## Element list
| Name            			| Element type 	| ID              	|
|-----------------			|--------------	|-----------------	|
| Main Widget     			| QWidget  	| #ClientForm        	|
| Play button     			| QPushButton  	| #playBtn        	|
| Settings button 			| QPushButton  	| #settb          	|
| Nickname Line   			| QLineEdit    	| #nickname       	|
| Version list    			| QComboBox    	| #versionList    	|
| Fabric chekbox  			| QCheckBox    	| #fabricb        	|
| Bottom panel    			| QWidget      	| #bottomWidget   	|
| Progress panel  			| QWidget      	| #progressWidget 	|
| Progress label  			| QLabel       	| #pLabel         	|
| Progress bar    			| QProgressBar 	| #progressBar    	|
| Logo label      			| QLabel       	| #logo           	|
| Java args edit                	| QLineEdit   	| #jvmaddargs     	|
| Ram slider                    	| QSlider     	| #ramslider      	|
| Minecraft fullscreen checkbox 	| QCheckBox   	| #isMcFullscreen 	|
| Theme list                    	| QComboBox   	| #themexBox      	|
| Minecraft path edit           	| QLineEdit   	| #mcPathEdit     	|
| Minecraft path button         	| QPushButton 	| #mcPathSelect   	|
| Minecraft open folder button  	| QPushButton 	| #mcFolderBtn    	|
| Settings save button          	| QPushButton 	| #settsaveb      	|
| Settings main widget          	| QWidget     	| #qq             	|
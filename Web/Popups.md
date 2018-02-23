# Popup without any library support

## css
Note that the CSS is setting the size of the popup, the margins center it in the window

	.POPoverlay {
		position: fixed;
		top: 0;
		left: 0;
		height: 100%;
		width: 100%;
		background: rgb(0,0,0);
		background: transparent\9;
		background: rgba(0,0,0,0.5);
		filter: progid:DXImageTransform.Microsoft.gradient(startColorstr=#7f000000,endColorstr=#7f000000);
		zoom: 1;
		z-index: 10;
	}
	
	.POPmodal {
		width: 440px;
		height: 200px;
		padding-top: 10px;
		padding-left: 10px;
		padding-right: 10px;
		position: fixed;
		top: 50%;
		left: 50%;
		margin-top: -100px;
		margin-left: -220px;
		background-color: white;
		text-align: center;
		z-index: 11; /* 1px higher than the POPoverlay layer */
	}	

## html
	
	<div class="POPoverlay"></div>
	<div class="POPmodal">
		<h2>Please Validate the Operation </h2>
		<p>Insert your smartcard.</p>
	</div>
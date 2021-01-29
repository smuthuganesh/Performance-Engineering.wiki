`Action()`
`{`
	`int i;`

	`web_set_sockets_option("SSL_VERSION", "AUTO");`
	`web_set_sockets_option("MAX_CONNECTIONS_PER_HOST", "20000");`
	`web_set_sockets_option("MAX_TOTAL_CONNECTIONS", "50");`
	
	`for (i=0; i<50; i++) {`
		`lr_save_int(i, "I");`
			
		`web_websocket_connect("ID={I}", "URI=wss://localhost:5000/socket.io/?EIO=3&transport=websocket", "Origin=https://localhost", LAST);		`
	`}	`
	
	`for ( ; ; ) {`
		`for (i=0; i<50; i++) {`
			`lr_save_int(i, "I");`
				
			`web_websocket_send("ID={I}", "Buffer=2::", "IsBinary=false", LAST);		`
		`}			`
	`}`
	
	`return 0;`
`}`

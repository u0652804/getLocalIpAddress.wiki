Welcome to the getLocalIpAddress wiki!
# 說明:
getIP 分為兩類:
1. local IP address : 作為Server使用時 提供IP 給Clinet連線
2. public IP address: 外部IP, 浮動值, 取得連線到外部Server時自己所使用的IP. 可用以做IP 查詢定位.
此紀錄提供幾種參考方法取得 local IP

# Main code
        textView1 = (TextView) findViewById(R.id.textview1);

        String ip = getLocalIpAddress();
        if(ip == null || ip.equals(""))
            textView1.setText("NULL or space");
        else
            textView1.setText(ip);
# method
## method1 code
    // get ip address
    public String getLocalIpAddress(){
        try {
            for (Enumeration<NetworkInterface> en = NetworkInterface.getNetworkInterfaces();
                 en.hasMoreElements();) {
                NetworkInterface intf = en.nextElement();
                for (Enumeration<InetAddress> enumIpAddr = intf.getInetAddresses(); enumIpAddr.hasMoreElements();) {
                    InetAddress inetAddress = enumIpAddr.nextElement();
                    if (!inetAddress.isLoopbackAddress() && inetAddress instanceof Inet4Address) {
                        return inetAddress.getHostAddress();
                    }
                }
            }
        } catch (Exception ex) {
            Log.e("IP Address", ex.toString());
        }
        return null;
    }

## method2 code
    try(final DatagramSocket socket = new DatagramSocket()){
    	socket.connect(InetAddress.getByName("8.8.8.8"), 10002);
    	String ip = socket.getLocalAddress().getHostAddress();
    	return ip;
    }

## method3 code
	Socket socket = new Socket();
	socket.connect(new InetSocketAddress("google.com", 80));
	return socket.getLocalAddress().toString();

## method4 code
        InetAddress localhost = InetAddress.getLocalHost(); 
        System.out.println("System IP Address : " + (localhost.getHostAddress()).trim()); 

		
# manifest permission
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

# reference
[https://stackoverflow.com/questions/6064510/how-to-get-ip-address-of-the-device-from-code](https://stackoverflow.com/questions/6064510/how-to-get-ip-address-of-the-device-from-code/6071963#6071963)
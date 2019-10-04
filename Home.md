Welcome to the getLocalIpAddress wiki!
# Main code
        textView1 = (TextView) findViewById(R.id.textview1);

        String ip = getLocalIpAddress();
        if(ip == null || ip.equals(""))
            textView1.setText("NULL or space");
        else
            textView1.setText(ip);
# method code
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

# manifest permission
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

# reference
[https://stackoverflow.com/questions/6064510/how-to-get-ip-address-of-the-device-from-code](https://stackoverflow.com/questions/6064510/how-to-get-ip-address-of-the-device-from-code/6071963#6071963)
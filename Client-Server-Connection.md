There are three levels of connections between the client and the server.
* [HTTP](https://github.com/SEMT2Group1/CASPER_Android_Client/wiki/REST)
* [TCP Socket](https://github.com/SEMT2Group1/CASPER_Android_Client/wiki/TCP-Socket)
* [UDP Socket](https://github.com/SEMT2Group1/CASPER_Android_Client/wiki/UDP-Socket)

We use a number of Protocolls to transfer data between the client and server, one common practice is to use Uint ( unsigned integers) these are not supported in Java, this makes a problem for the Android client and has to be fixed using a workaround.

>    
     /**
     * Takes a Bytearray and converts it to an "unsigned int" represented in Java by a long
     * @param bytes
     * @return
     */
    public long getNumberFromBytes(byte[] bytes){
        int first,second,third,forth;
        long result;
        first =  0x000000FF & (int)bytes[0];
        second = 0x000000FF & (int)bytes[1];
        third =  0x000000FF & (int)bytes[2];
        forth =  0x000000FF & (int)bytes[3];
        result = (first<<24|second<<16|third<<8|forth)& 0xFFFFFFFFL;
        return result;
    }
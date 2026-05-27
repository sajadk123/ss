{
  "id": 3,
  "userId": 0,
  "up": 0,
  "down": 0,
  "total": 0,
  "remark": "Vercl",
  "enable": true,
  "expiryTime": 0,
  "trafficReset": "never",
  "lastTrafficResetTime": 0,
  "listen": "",
  "port": 2021,
  "protocol": "vless",
  "settings": {
    "clients": [],
    "decryption": "none",
    "encryption": "none"
  },
  "streamSettings": {
    "network": "xhttp",
    "security": "none",
    "xhttpSettings": {
      "path": "/relay",
      "host": "",
      "mode": "packet-up",
      "xPaddingBytes": "100-1000",
      "xPaddingObfsMode": false,
      "xPaddingKey": "",
      "xPaddingHeader": "",
      "xPaddingPlacement": "",
      "xPaddingMethod": "",
      "sessionPlacement": "",
      "sessionKey": "",
      "seqPlacement": "",
      "seqKey": "",
      "uplinkDataPlacement": "",
      "uplinkDataKey": "",
      "scMaxEachPostBytes": "1000000",
      "noSSEHeader": false,
      "scMaxBufferedPosts": 30,
      "scStreamUpServerSecs": "20-80",
      "serverMaxHeaderBytes": 0,
      "headers": {}
    }
  },
  "tag": "inbound-2021",
  "sniffing": {
    "enabled": false
  },
  "clientStats": null,
  "nodeId": null,
  "fallbackParent": null,
  "_cachedInbound": {
    "port": 2021,
    "listen": "",
    "_protocol": "vless",
    "settings": {
      "protocol": "vless",
      "vlesses": [],
      "decryption": "none",
      "encryption": "none",
      "fallbacks": [],
      "testseed": []
    },
    "stream": {
      "network": "xhttp",
      "security": "none",
      "externalProxy": [],
      "tls": {
        "sni": "",
        "minVersion": "1.2",
        "maxVersion": "1.3",
        "cipherSuites": "",
        "rejectUnknownSni": false,
        "disableSystemRoot": false,
        "enableSessionResumption": false,
        "certs": [
          {
            "useFile": true,
            "certFile": "",
            "keyFile": "",
            "cert": "",
            "key": "",
            "oneTimeLoading": false,
            "usage": "encipherment",
            "buildChain": false
          }
        ],
        "alpn": [
          "h2",
          "http/1.1"
        ],
        "echServerKeys": "",
        "settings": {
          "fingerprint": "chrome",
          "echConfigList": ""
        }
      },
      "reality": {
        "show": false,
        "xver": 0,
        "target": "www.sony.com:443",
        "serverNames": "www.sony.com",
        "privateKey": "",
        "minClientVer": "",
        "maxClientVer": "",
        "maxTimediff": 0,
        "shortIds": "26,19edd5b860f36f57,2fc0,1e07fa,fde6b684,d88292e7c8,27a7db80f1c5,d2c25afc55ea49",
        "mldsa65Seed": "",
        "settings": {
          "publicKey": "",
          "fingerprint": "chrome",
          "serverName": "",
          "spiderX": "/",
          "mldsa65Verify": ""
        }
      },
      "tcp": {
        "acceptProxyProtocol": false,
        "type": "none",
        "request": {
          "version": "1.1",
          "method": "GET",
          "path": [
            "/"
          ],
          "headers": []
        },
        "response": {
          "version": "1.1",
          "status": "200",
          "reason": "OK",
          "headers": []
        }
      },
      "kcp": {
        "mtu": 1350,
        "tti": 20,
        "upCap": 5,
        "downCap": 20,
        "cwndMultiplier": 1,
        "maxSendingWindow": 2097152
      },
      "ws": {
        "acceptProxyProtocol": false,
        "path": "/",
        "host": "",
        "headers": [],
        "heartbeatPeriod": 0
      },
      "grpc": {
        "serviceName": "",
        "authority": "",
        "multiMode": false
      },
      "httpupgrade": {
        "acceptProxyProtocol": false,
        "path": "/",
        "host": "",
        "headers": []
      },
      "xhttp": {
        "path": "/relay",
        "host": "",
        "mode": "packet-up",
        "xPaddingBytes": "100-1000",
        "xPaddingObfsMode": false,
        "xPaddingKey": "",
        "xPaddingHeader": "",
        "xPaddingPlacement": "",
        "xPaddingMethod": "",
        "sessionPlacement": "",
        "sessionKey": "",
        "seqPlacement": "",
        "seqKey": "",
        "uplinkDataPlacement": "",
        "uplinkDataKey": "",
        "scMaxEachPostBytes": "1000000",
        "noSSEHeader": false,
        "scMaxBufferedPosts": 30,
        "scStreamUpServerSecs": "20-80",
        "serverMaxHeaderBytes": 0,
        "headers": []
      },
      "hysteria": {
        "version": 2,
        "auth": "",
        "udpIdleTimeout": 60
      },
      "finalmask": {
        "tcp": [],
        "udp": []
      }
    },
    "tag": "inbound-2021",
    "sniffing": {
      "enabled": false,
      "destOverride": [
        "http",
        "tls",
        "quic",
        "fakedns"
      ],
      "metadataOnly": false,
      "routeOnly": false,
      "ipsExcluded": [],
      "domainsExcluded": []
    },
    "clientStats": null
  }
}
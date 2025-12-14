Welcome to the AdvanceOS-for-cardputer wiki!

# ESP Project Remote Controll
the cardputer can use as remote controll on other esp devices!!!
How To Use ESP Project Remote Controll
here is example video to controll on your esp devices
link
Go To Extra-> ESP Project Remote Control-> create command file

Choose file name , recomend the divece purpuse like "my led stripe" or "my rc car" etc...
choose DeviceID. you can keep it "all"(recomanded)(all send to all devices)
Add As Much Commands that you need( don't forget to give the commands a name)
Save The File!!

After save choose "open RC file directory"
open Your File and Send Your Commands easely!! (you always can edit the commands in text editor)



Recive Device Code!!
look at the line CommandEntry commands[]
add the command in the left side and the function name in the right 




# ESP Project Remote Control
The Cardputer can be used as a remote control for other ESP devices!

## How to Use ESP Project Remote Control
Here is an example video showing how to control your ESP devices: [link]

1. Go to **Extra → ESP Project Remote Control → Create Command File**  
2. Choose a file name. It is recommended to use the device’s purpose, e.g. *"my LED strip"* or *"my RC car"*.  
3. Choose a **DeviceID**. You can keep it as `"all"` (recommended), which will send commands to all devices.  
4. Add as many commands as you need (don’t forget to give each command a name).  
5. Save the file!

After saving, choose **Open RC File Directory**.  
Open your file and send your commands easily! (You can always edit the commands later in a text editor.)







## Code For ESP Core 2 (best for platformIO or arduino ide esp core 2)

```cpp
#include <Arduino.h>
#include <esp_now.h>
#include <WiFi.h>

String DeviceID = "all";
void Function1() {
  Serial.println("Hello From Function 1");
}

void Function2() {
  Serial.println("Hello From Function 2");
}

void Function3() {
  Serial.println("hello to you");
}
typedef void (*CommandFunction)();
struct CommandEntry {
  const char *name;
  CommandFunction func;
};
// commant string (in left) run function (in right)
CommandEntry commands[] = {
  { "func1", Function1 },
  { "func2", Function2 },
  { "say hello to me", Function3 },
};
void runCommandByName(const String &full)
{
    int sep = full.indexOf(':');
    if (sep == -1)
        return;

    String target = full.substring(0, sep);
    String name = full.substring(sep + 1);
    if (target != "all")// if all pass
    {
        if (target != DeviceID)// if not all but it's same device id pass
        {
            return;// if not all and not device id ignore the messege
        }
    }
    for (auto &cmd : commands)// run function by command
    {
        if (name == cmd.name)
        {
            cmd.func();
            return;
        }
    }

    Serial.println("Unknown command: " + name);
}

void OnReceive(const uint8_t *mac, const uint8_t *data, int len)
{
    //Serial.print("Message Received: ");
    String msg = "";
    for (int i = 0; i < len; i++)
        msg += (char)data[i];

    runCommandByName(msg); // ← מפעיל פונקציה בעלת אותו שם
  //  Serial.println(msg);
    // tft.println(msg);
}

void setup()
{
    Serial.begin(115200);
    WiFi.mode(WIFI_STA);
    WiFi.disconnect();

    if (esp_now_init() != ESP_OK)
    {
        Serial.println("ESP-NOW init failed!");
        return;
    }

    esp_now_register_recv_cb(OnReceive);
// your setup here
}

void loop() 
{
// your setup here
}
```



## Code For ESP Core 3 (for arduino ide esp core 3)


```cpp
#include <Arduino.h>
#include <esp_now.h>
#include <WiFi.h>


String DeviceID = "all";

void Function1() {
  Serial.println("Hello From Function 1");
}

void Function2() {
  Serial.println("Hello From Function 2");
}

void Function3() {
  Serial.println("hello to you");
}
typedef void (*CommandFunction)();
struct CommandEntry {
  const char *name;
  CommandFunction func;
};
// commant string (in left) run function (in right)
CommandEntry commands[] = {
  { "func1", Function1 },
  { "func2", Function2 },
  { "say hello to me", Function3 },
};
void runCommandByName(const String &full) {
  Serial.println(full);

  int sep = full.indexOf(':');
  if (sep == -1)
    return;

  String target = full.substring(0, sep);
  String name = full.substring(sep + 1);
  if (target != "all")  // if all pass
  {
    if (target != DeviceID)  // if not all but it's same device id pass
    {
      return;  // if not all and not device id ignore the messege
    }
  }
  for (auto &cmd : commands)  // run function by command
  {
    if (name == cmd.name) {
      cmd.func();
      return;
    }
  }

  Serial.println("Unknown command: " + name);
}

void OnReceive(const esp_now_recv_info *info, const uint8_t *data, int len) {
  // Serial.print("From MAC: ");
  char macStr[18];
  snprintf(macStr, sizeof(macStr), "%02X:%02X:%02X:%02X:%02X:%02X",
           info->src_addr[0], info->src_addr[1], info->src_addr[2],
           info->src_addr[3], info->src_addr[4], info->src_addr[5]);
  //Serial.println(macStr);

  // Serial.print("Message: ");
  String msg;
  for (int i = 0; i < len; i++) msg += (char)data[i];
  // Serial.println(msg);
  runCommandByName(msg);  
}

void setup() {
  Serial.begin(115200);

  WiFi.mode(WIFI_STA);
  WiFi.disconnect();

  if (esp_now_init() != ESP_OK) {
    Serial.println("ESP-NOW init failed!");
    return;
  }
  esp_now_register_recv_cb(OnReceive);
// your setup here

}

void loop()
 {
// your loop here

}
```
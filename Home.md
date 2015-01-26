Welcome to the Kamato wiki!

## For up to date information

***

### Main Pages

* [Channel Teach]
* var Channel = require('./Classes/Channel.js');
* var cl = new Channel({ channel: '頻道名稱', room: '房間名稱', socket: socket, io: io, auto: true });
* 取得該頻道所有房間與人員：
*    cl.watchallroom();
* 取得同一頻道特定房間所有人員
*    cl.watchoneroom('頻道名稱');
* 發送資料給特定對象：
*    cl.PM(id, data);
* 從房間內選取不重複之組別發送資料：
*    cl.RM(count, data);
* 從房間內發送除自己以外所有人都會接收到之資料
*    cl.BM(data);

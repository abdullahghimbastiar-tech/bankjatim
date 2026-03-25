import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(debugShowCheckedModeBanner: false, home: HomePage());
  }
}

class HomePage extends StatelessWidget {
  final List<Map<String, dynamic>> menu = [
    {"icon": Icons.send, "title": "Transfer"},
    {"icon": Icons.payment, "title": "Bayar"},
    {"icon": Icons.phone_android, "title": "Pulsa"},
    {"icon": Icons.account_balance_wallet, "title": "Top Up"},
    {"icon": Icons.receipt, "title": "Tagihan"},
    {"icon": Icons.history, "title": "Riwayat"},
    {"icon": Icons.qr_code, "title": "QRIS"},
    {"icon": Icons.more_horiz, "title": "Lainnya"},
  ];

  final List<Map<String, String>> transaksi = [
    {"title": "Transfer ke flora ghania azzahra", "date": "12 Mar 2026"},
    {"title": "Bayar PDAM", "date": "20 Mar 2026"},
    {"title": "Isi Pulsa", "date": "21 Mar 2026"},
  ];

  final int notifCount = 3;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.red,
      body: Column(
        children: [
          // ================= HEADER =================
          Container(
            padding: EdgeInsets.only(top: 50, left: 20, right: 20, bottom: 20),
            decoration: BoxDecoration(
              gradient: LinearGradient(
                colors: [Colors.red, Colors.redAccent],
                begin: Alignment.topLeft,
                end: Alignment.bottomRight,
              ),
            ),
            child: Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                // TEXT KIRI
                Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      "Bank Jatim Mobile",
                      style: TextStyle(color: Colors.white, fontSize: 16),
                    ),
                    SizedBox(height: 8),
                    Text(
                      "Hallo, Irfani Zahrizal",
                      style: TextStyle(color: Colors.white, fontSize: 18),
                    ),
                    SizedBox(height: 8),
                    Text(
                      "Rp 12.500.000",
                      style: TextStyle(
                        color: Colors.white,
                        fontSize: 24,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ],
                ),

                // NOTIFIKASI
                Stack(
                  children: [
                    Icon(Icons.notifications, color: Colors.white, size: 30),

                    if (notifCount > 0)
                      Positioned(
                        right: 0,
                        child: Container(
                          padding: EdgeInsets.all(4),
                          decoration: BoxDecoration(
                            color: Colors.yellow,
                            shape: BoxShape.circle,
                          ),
                          child: Text(
                            "$notifCount",
                            style: TextStyle(
                              color: Colors.red,
                              fontSize: 10,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                        ),
                      ),
                  ],
                ),
              ],
            ),
          ),

          // ================= BODY =================
          Expanded(
            child: Container(
              padding: EdgeInsets.all(16),
              decoration: BoxDecoration(
                color: Colors.white,
                borderRadius: BorderRadius.vertical(top: Radius.circular(25)),
              ),
              child: ListView(
                children: [
                  // ===== MENU GRID =====
                  GridView.builder(
                    shrinkWrap: true,
                    physics: NeverScrollableScrollPhysics(),
                    itemCount: menu.length,
                    gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                      crossAxisCount: 4,
                      mainAxisSpacing: 15,
                      crossAxisSpacing: 10,
                    ),
                    itemBuilder: (context, index) {
                      return Column(
                        children: [
                          CircleAvatar(
                            radius: 25,
                            backgroundColor: Colors.red[100],
                            child: Icon(menu[index]["icon"], color: Colors.red),
                          ),
                          SizedBox(height: 8),
                          Text(
                            menu[index]["title"],
                            style: TextStyle(fontSize: 12),
                          ),
                        ],
                      );
                    },
                  ),

                  SizedBox(height: 20),

                  // ===== BANNER =====
                  Container(
                    height: 120,
                    decoration: BoxDecoration(
                      color: Colors.red[100],
                      borderRadius: BorderRadius.circular(15),
                    ),
                    child: Center(
                      child: Text(
                        "Promo Bank Jatim",
                        style: TextStyle(
                          fontSize: 16,
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                    ),
                  ),

                  SizedBox(height: 20),

                  // ===== TRANSAKSI =====
                  Text(
                    "Transaksi Terakhir",
                    style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
                  ),

                  SizedBox(height: 10),

                  ListView.builder(
                    shrinkWrap: true,
                    physics: NeverScrollableScrollPhysics(),
                    itemCount: transaksi.length,
                    itemBuilder: (context, index) {
                      return Card(
                        elevation: 3,
                        shape: RoundedRectangleBorder(
                          borderRadius: BorderRadius.circular(10),
                        ),
                        child: ListTile(
                          leading: Icon(
                            Icons.monetization_on,
                            color: Colors.red,
                          ),
                          title: Text(transaksi[index]["title"]!),
                          subtitle: Text(transaksi[index]["date"]!),
                          trailing: Icon(Icons.arrow_forward_ios, size: 16),
                        ),
                      );
                    },
                  ),
                ],
              ),
            ),
          ),
        ],
      ),
    );
  }
}

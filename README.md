<img width="48" height="48" alt="ic_launcher" src="https://github.com/user-attachments/assets/30447c5a-a35b-4bf0-a77e-84d5104c19dd" />
# village-local_jobs-app
college project
import 'package:flutter/material.dart';
import 'worker_list_screen.dart';

class Job {
  final String title;
  final String work;
  final String salary;
  final String employer;
  final String phone;
  final String imageUrl;

  Job({
    required this.title,
    required this.work,
    required this.salary,
    required this.employer,
    required this.phone,
    required this.imageUrl
  });
}

class HomeScreen extends StatelessWidget {
  HomeScreen({super.key});

  final List<Job> latestJobs = [
    Job(title: "Crop Farming", work: "Plowing Fields", salary: "₹5000", employer: "Ramesh", phone: "9898989898", imageUrl: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ1Q3nfR2fEuNJ1_3KWT9ajo7OUB72UzsqJqQ&s"),
    Job(title: "Dairy Farming", work: "Milk Collection", salary: "₹6000", employer: "Suresh", phone: "9876543210", imageUrl: "https://c8.alamy.com/comp/2XK4N6P/cows-on-the-pasture-dairy-farming-illustration-2XK4N6P.jpg"),
    Job(title: "Plumber", work: "Bathroom Fitting", salary: "₹7000", employer: "Rakesh", phone: "9123456789", imageUrl: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRsKGu7H1p9SE4cOKKqPOBy1Bo3IBThbnTC3Q&s"),
    Job(title: "Electrician", work: "Home Wiring", salary: "₹8000", employer: "Mahesh", phone: "9988776655", imageUrl: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR7oo7Hj7MFvzRzevw_YwDpZo-0A56z3gmE8Q&s"),
    Job(title: "Carpenter", work: "Furniture Making", salary: "₹6500", employer: "Rajesh", phone: "9234567890", imageUrl: "https://www.shutterstock.com/image-vector/classic-worker-carpenter-vector-civil-600nw-2485309197.jpg"),
    Job(title: "Tea Stall", work: "Serving Tea", salary: "₹4000", employer: "Sunil", phone: "9012345678", imageUrl: "https://www.shutterstock.com/image-vector/street-tea-shop-hotel-chai-260nw-2545600491.jpg"),
    Job(title: "Grocery Shop", work: "Billing & Stock", salary: "₹5000", employer: "Anil", phone: "9234987654", imageUrl: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRt76pGjPC4TIJ5SGhrb9RF9-MbdVNKRullvw&s"),
    Job(title: "Welder", work: "Metal Work", salary: "₹8500", employer: "Vikas", phone: "9123450987", imageUrl: "https://media.istockphoto.com/id/904834318/vector/hand-drawn-symbol-welder-black-silhouette-vector.jpg?s=612x612&w=0&k=20&c=jhSbHpeXFM0eyFeSuUkVy2xOxn-yFQT0d0j8A16w3NM="),
    Job(title: "Handicrafts", work: "Pottery Making", salary: "₹4500", employer: "Deepak", phone: "9988771122", imageUrl: "https://m.media-amazon.com/images/I/71X0fUkJeaL._AC_UF350,350_QL80_.jpg"),
  ];

  final List<Map<String, dynamic>> categoryGroups = [
    {
      "title": "Agriculture & Farming",
      "items": [
        {"name": "Crop Farming", "icon": Icons.grass},
        {"name": "Dairy Farming", "icon": Icons.free_breakfast},
        {"name": "Poultry Farming", "icon": Icons.egg},
        {"name": "Farm Labor", "icon": Icons.agriculture},
        {"name": "Organic Farming", "icon": Icons.eco},
        {"name": "Tractor Driver", "icon": Icons.agriculture_outlined},
      ]
    },
    {
      "title": "Skill & Trade Jobs",
      "items": [
        {"name": "Electrician", "icon": Icons.electrical_services},
        {"name": "Plumber", "icon": Icons.plumbing},
        {"name": "Carpenter", "icon": Icons.chair},
        {"name": "Mechanic", "icon": Icons.build},
        {"name": "Welder", "icon": Icons.construction},
        {"name": "Mason", "icon": Icons.home_repair_service},
      ]
    },
    {
      "title": "Local Business Jobs",
      "items": [
        {"name": "Grocery Shop", "icon": Icons.store},
        {"name": "Mobile Repair", "icon": Icons.phone_android},
        {"name": "Fertilizer Shop", "icon": Icons.local_florist},
        {"name": "Tea / Food Stall", "icon": Icons.local_cafe},
        {"name": "Stationery Shop", "icon": Icons.menu_book},
      ]
    },
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: const BoxDecoration(
          gradient: LinearGradient(
            colors: [Color(0xff1c1c3c), Color(0xff4b2b7f)],
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
          ),
        ),
        child: SafeArea(
          child: SingleChildScrollView(
            padding: const EdgeInsets.all(16),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                // AppBar
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    const Text(
                      "Village Jobs",
                      style: TextStyle(
                          color: Colors.white,
                          fontSize: 26,
                          fontWeight: FontWeight.bold),
                    ),
                    IconButton(
                      icon: const Icon(Icons.assignment, color: Colors.white),
                      onPressed: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                              builder: (_) =>
                                  WorkerListScreen(category: "All")),
                        );
                      },
                    ),
                  ],
                ),
                const SizedBox(height: 20),

                // Latest Jobs Section (Horizontal Scroll)
                const Text(
                  "Latest Jobs",
                  style: TextStyle(
                      fontSize: 22,
                      color: Colors.white,
                      fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 12),
                SizedBox(
                  height: 200,
                  child: ListView.builder(
                    scrollDirection: Axis.horizontal,
                    itemCount: latestJobs.length,
                    itemBuilder: (context, index) {
                      final job = latestJobs[index];
                      return Container(
                        width: 250,
                        margin: const EdgeInsets.only(right: 16),
                        decoration: BoxDecoration(
                          gradient: LinearGradient(
                            colors: [Colors.purple.shade700, Colors.deepPurple.shade400],
                            begin: Alignment.topLeft,
                            end: Alignment.bottomRight,
                          ),
                          borderRadius: BorderRadius.circular(20),
                          boxShadow: const [
                            BoxShadow(
                              color: Colors.black45,
                              offset: Offset(2, 4),
                              blurRadius: 6,
                            )
                          ],
                        ),
                        child: Padding(
                          padding: const EdgeInsets.all(12),
                          child: Column(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: [
                              ClipRRect(
                                borderRadius: BorderRadius.circular(12),
                                child: Image.network(job.imageUrl,
                                    height: 80, width: double.infinity, fit: BoxFit.cover),
                              ),
                              const SizedBox(height: 8),
                              Text(job.title,
                                  style: const TextStyle(
                                      color: Colors.white,
                                      fontSize: 16,
                                      fontWeight: FontWeight.bold)),
                              Text(job.work,
                                  style: const TextStyle(color: Colors.white70)),
                              const SizedBox(height: 4),
                              Text("Salary: ${job.salary}",
                                  style: const TextStyle(color: Colors.white70)),
                              const SizedBox(height: 4),
                              Text("Employer: ${job.employer}",
                                  style: const TextStyle(color: Colors.white70)),
                              const Spacer(),
                              Row(
                                mainAxisAlignment: MainAxisAlignment.end,
                                children: [
                                  IconButton(
                                      onPressed: () {},
                                      icon: const Icon(Icons.call,
                                          color: Colors.green)),
                                  IconButton(
                                      onPressed: () {},
                                      icon: const Icon(Icons.message,
                                          color: Colors.blue)),
                                ],
                              ),
                            ],
                          ),
                        ),
                      );
                    },
                  ),
                ),

                const SizedBox(height: 30),

                // Premium Categories
                const Text(
                  "Premium Categories",
                  style: TextStyle(
                      fontSize: 20,
                      color: Color(0xffffd700),
                      fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 12),

                ...categoryGroups.map((group) {
                  return Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Text(
                        group["title"],
                        style: const TextStyle(
                            color: Color(0xffffd700),
                            fontSize: 18,
                            fontWeight: FontWeight.bold),
                      ),
                      const SizedBox(height: 8),
                      ...group["items"].map<Widget>((item) {
                        return ListTile(
                          leading: Icon(item["icon"] as IconData,
                              color: Colors.amber, size: 28),
                          title: Text(item["name"].toString(),
                              style: const TextStyle(color: Colors.white)),
                          trailing: const Icon(Icons.arrow_forward_ios,
                              color: Colors.white54, size: 18),
                          onTap: () {
                            Navigator.push(
                              context,
                              MaterialPageRoute(
                                  builder: (_) => WorkerListScreen(
                                      category: item["name"].toString())),
                            );
                          },
                        );
                      }).toList(),
                      const SizedBox(height: 15),
                    ],
                  );
                }).toList(),
              ],
            ),
          ),
        ),                                               //home screen code in  .dart
      ),
    );
  }
}



import 'package:flutter/material.dart';
import '../models/job.dart';

class JobCard extends StatelessWidget {
  final Job job;
  final VoidCallback onTap;

  const JobCard({
    super.key,
    required this.job,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: Container(
        margin: const EdgeInsets.only(bottom: 14),
        padding: const EdgeInsets.all(18),
        decoration: BoxDecoration(
          gradient: const LinearGradient(
            colors: [Color(0xff4b2bff), Color(0xff8d45ff)],
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
          ),
          borderRadius: BorderRadius.circular(18),
          boxShadow: [
            BoxShadow(
              color: Colors.black.withOpacity(0.3),
              blurRadius: 12,
              offset: const Offset(0, 4),
            ),
          ],
        ),

        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [

            // TITLE
            Text(
              job.title,
              style: const TextStyle(
                fontSize: 20,
                color: Colors.white,
                fontWeight: FontWeight.bold,
              ),
            ),
            const SizedBox(height: 8),

            // WORK + Salary
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text(
                  job.work,
                  style: const TextStyle(color: Colors.white70, fontSize: 16),
                ),
                Text(
                  "₹ ${job.salary}",
                  style: const TextStyle(
                    fontSize: 17,
                    color: Colors.amber,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ],
            ),

            const SizedBox(height: 10),

            // DESCRIPTION
            Text(
              job.description,
              maxLines: 3,
              overflow: TextOverflow.ellipsis,
              style: const TextStyle(fontSize: 15, color: Colors.white70),
            ),
          ],
        ),
      ),
    );
  }
}


final List<Map<String, dynamic>> workerCategories = [
  {
    "title": "Agriculture & Farming",
    "items": [
      "Crop Farming",
      "Dairy Farming",
      "Poultry Farming",
      "Farm Labor",
      "Organic Farming",
      "Tractor Driver",
    ]
  },
  {
    "title": "Skill & Trade Jobs",
    "items": [
      "Electrician",
      "Plumber",
      "Carpenter",
      "Mechanic",
      "Welder",
      "Mason",
    ]
  },
  {
    "title": "Local Business Jobs",
    "items": [
      "Grocery Shop",
      "Mobile Repair",
      "Fertilizer Shop",
      "Tea / Food Stall",
      "Stationery Shop",
    ]
  },
  {
    "title": "Government & Community",
    "items": [
      "Anganwadi Worker",
      "ASHA Worker",
      "Panchayat Helper",
    ]
  },
  {
    "title": "Self-Employment",
    "items": [
      "Handicrafts",
      "Milk / Dairy Supply",
      "Pickle / Papad / Achar Making",
    ]
  },
];




import 'package:flutter/material.dart';
import 'package:iconsax/iconsax.dart';
import 'worker_profile_screen.dart';

class WorkerListScreen extends StatefulWidget {
  final String category;
  const WorkerListScreen({super.key, required this.category});

  @override
  State<WorkerListScreen> createState() => _WorkerListScreenState();
}

class _WorkerListScreenState extends State<WorkerListScreen> {
  TextEditingController searchController = TextEditingController();

  List<Map<String, dynamic>> workers = [
    {
      "name": "Ramesh Kumar",
      "phone": "9876543210",
      "image": "https://cdn.pixabay.com/photo/2025/05/10/10/38/plumber-9590954_1280.png",
      "category": "Plumber",
      "skill": "Pipeline Repair, Motor Fix",
      "village": "Gorakhpur",
      "rating": 4.8,
      "description": "5 years experience in plumbing and water motor repairing."
    },
    {
      "name": "Suresh Yadav",
      "phone": "9876543211",
      "image": "https://img.lovepik.com/png/20231114/electrical-engineering-clipart-electrician-with-machines-and-tools-cartoon-vector_583762_wh1200.png",
      "category": "Electrician",
      "skill": "House Wiring, Fan & Motor",
      "village": "Varanasi",
      "rating": 4.6,
      "description": "Certified electrician available for home services."
    },
    {
      "name": "Amit Patel",
      "phone": "9876543212",
      "image": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRCcZBF20iOaZ82fbHQ7FPITldCCXvBomKLQQ&s",
      "category": "Carpenter",
      "skill": "Furniture & Interior Work",
      "village": "Lucknow",
      "rating": 4.9,
      "description": "Professional carpenter with modular furniture specialization."
    },
    {
      "name": "Vikas Sharma",
      "phone": "9876543213",
      "image":///////////// select your self/////////////
      "category": "Mechanic",
      "skill": "Bike & Scooty Repair",
      "village": "Kanpur",
      "rating": 4.2,
      "description": "Expert in engine repairing. Home service available."
    },
    {
      "name": "Imran Khan",
      "phone": "9876543214",
      "image": ////////select your self.////////
      "category": "Welder",
      "skill": "Gate, grill & shed welding",
      "village": "Ayodhya",
      "description": "High quality welding and fabrication for shops & homes."
    },
    {
      "name": "Rohit Verma",
      "phone": "9876543215",
      "image": ///////////////select your self///////////////
      "category": "Mason",
      "skill": "Construction, Tiles",
      "village": "Ballia",
      "description": "10 years experience in building construction and tiling work."
    },
    {
      "name": "Sunil Gupta",
      "phone": "9876543216",
      "image": ///////////////select your self///////////////////
      "category": "Tractor Driver",
      "skill": "Field plowing & harvest",
      "village": "Azamgarh",
      "description": "Experienced tractor driver available for farming season."
    },
    {
      "name": "Mukesh Singh",
      "phone": "9876543217",
      "image": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcScTTHu8G4cJTrkF-FGYd_w37isL8ITDtHeaw&s",
      "category": "Farm Labor",
      "skill": "Crop Cutting & Loading",
      "village": "Mirzapur",
      "description": "Daily wage worker available for agriculture related work."
    },
    
    {
      "name": "Jatin Yadav",
      "phone": "9876543219",
      "image": ////////////select your self////////////////
      "category": "Dairy Farming",
      "skill": "Cow & Buffalo care",
      "village": "Pratapgarh",
      "description": "Milk supply and dairy management specialist."
    },
    
    
    {
      "name": "Deepak Maurya",
      "phone": "9876543222",
      "image": ///////select your self/////////////////
      "category": "Tea / Food Stall",
      "skill": "Snacks & Catering",
      "village": "Basti",
      "description": "Delicious tea & catering available for events."
    },
    {
      "name": "Santosh Pandey",
      "phone": "9876543223",
      "image": "https://content3.jdmagicbox.com/comp/lucknow/k7/0522px522.x522.130130163351.x2k7/catalogue/balaji-stationery-gomti-nagar-lucknow-stationery-shops-vdjrp5m4e6.jpg",
      "category": "Stationery Shop",
      "skill": "Books & Photocopy",
      "village": "Deoria",
      "description": "Photocopy, printing & education material."
    },
  ];

  String selectedVillage = "All";

  @override
  Widget build(BuildContext context) {
    List<String> villages = ["All", ...{for (var w in workers) w["village"]}];

    List filteredWorkers = workers.where((w) {
  return (selectedVillage == "All" || w["village"] == selectedVillage) &&
      (searchController.text.isEmpty ||
          w["name"].toLowerCase().contains(searchController.text.toLowerCase()) ||
          w["skill"].toLowerCase().contains(searchController.text.toLowerCase()) ||
          w["village"].toLowerCase().contains(searchController.text.toLowerCase()));
}).toList()
  ..sort((a, b) {
    double ratingA = (a["rating"] ?? 0).toDouble();
    double ratingB = (b["rating"] ?? 0).toDouble();
    return ratingB.compareTo(ratingA);
  });

    return Scaffold(
      backgroundColor: const Color(0xff0f1028),
      appBar: AppBar(
        title: Text("${widget.category} Workers"),
        backgroundColor: Colors.transparent,
        elevation: 0,
      ),

      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(children: [
          Container(
            padding: const EdgeInsets.symmetric(horizontal: 12),
            decoration: BoxDecoration(
                borderRadius: BorderRadius.circular(12),
                color: Colors.white10),
            child: TextField(
              controller: searchController,
              style: const TextStyle(color: Colors.white),
              onChanged: (v) => setState(() {}),
              decoration: const InputDecoration(
                border: InputBorder.none,
                hintText: "Search worker, skill, village...",
                hintStyle: TextStyle(color: Colors.white60),
                icon: Icon(Iconsax.search_normal, color: Colors.white60),
              ),
            ),
          ),

          const SizedBox(height: 14),

          // FILTER DROPDOWN
          Container(
            padding: const EdgeInsets.symmetric(horizontal: 12),
            decoration: BoxDecoration(
                color: Colors.white10,
                borderRadius: BorderRadius.circular(12)),
            child: DropdownButton(
              isExpanded: true,
              dropdownColor: const Color(0xff1a1c38),
              underline: const SizedBox(),
              value: selectedVillage,
              items: villages.map((v) => DropdownMenuItem(
                value: v,
                child: Text(v, style: const TextStyle(color: Colors.white)),
              )).toList(),
              onChanged: (v) => setState(() => selectedVillage = v!),
            ),
          ),

          const SizedBox(height: 16),

          Expanded(
            child: ListView.builder(
              itemCount: filteredWorkers.length,
              itemBuilder: (context, index) {
                final w = filteredWorkers[index];
                return GestureDetector(
                  onTap: () {
                    Navigator.push(context,
                        MaterialPageRoute(
                            builder: (_) => WorkerProfileScreen(worker: w)));
                  },
                  child: Container(
                    margin: const EdgeInsets.only(bottom: 16),
                    padding: const EdgeInsets.all(14),
                    decoration: BoxDecoration(
                      borderRadius: BorderRadius.circular(20),
                      gradient: LinearGradient(
                        colors: [Color(0xff22254C), Color(0xff3B3E6F)],
                        begin: Alignment.topLeft,
                        end: Alignment.bottomRight,
                      ),
                    ),
                    child: Row(children: [
                      Hero(
                        tag: w["image"],
                        child: ClipRRect(
                          borderRadius: BorderRadius.circular(14),
                          child: Image.network(w["image"],
                              height: 70, width: 70, fit: BoxFit.cover),
                        ),
                      ),
                      const SizedBox(width: 14),

                      Expanded(
                        child: Column(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: [
                              Text(w["name"],
                                  style: TextStyle(
                                      fontSize: 18,
                                      color: Colors.white,
                                      fontWeight: FontWeight.bold)),
                              Text(w["skill"],
                                  style: TextStyle(color: Colors.white70)),
                              Text("Village: ${w['village']}",
                                  style: TextStyle(color: Colors.white54)),
                              Row(children: [
                                Icon(Icons.star, color: Colors.amber, size: 18),
                                Text("${w['rating']}",
                                    style: TextStyle(color: Colors.white)),
                              ])
                            ]),
                      ),
                    ]),
                  ),
                );
              },
            ),
          ),
        ]),
      ),
    );
  }
}



import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';

class WorkerProfileScreen extends StatelessWidget {
  final Map<String, dynamic> worker;

  const WorkerProfileScreen({super.key, required this.worker});

  Future<void> call(String phone) async {
    Uri uri = Uri(scheme: "tel", path: phone);
    await launchUrl(uri);
  }

  Future<void> message(String phone) async {
    Uri uri = Uri.parse("https://wa.me/$phone?text=Hello! I need your service.");
    await launchUrl(uri);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xff0c0f27),

      body: SingleChildScrollView(
        child: Column(
          children: [
            Stack(
              children: [
                Hero(
                  tag: worker['name'],
                  child: Image.network(
                    worker['image'],
                    height: 330,
                    width: double.infinity,
                    fit: BoxFit.cover,
                  ),
                ),

                Positioned(
                  top: 40,
                  left: 10,
                  child: CircleAvatar(
                    backgroundColor: Colors.black54,
                    child: IconButton(
                      icon: const Icon(Icons.arrow_back, color: Colors.white),
                      onPressed: () => Navigator.pop(context),
                    ),
                  ),
                ),
              ],
            ),

            const SizedBox(height: 20),

            Container(
              width: double.infinity,
              padding: const EdgeInsets.all(18),
              margin: const EdgeInsets.symmetric(horizontal: 16),
              decoration: BoxDecoration(
                color: const Color(0xff1c1c3c),
                borderRadius: BorderRadius.circular(22),
                boxShadow: [
                  BoxShadow(
                    color: Colors.black.withOpacity(0.5),
                    blurRadius: 10,
                    offset: const Offset(2, 6),
                  ),
                ],
              ),

              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(worker['name'],
                      style: const TextStyle(fontSize: 26, fontWeight: FontWeight.bold, color: Colors.white)),

                  const SizedBox(height: 5),

                  Row(
                    children: [
                      const Icon(Icons.location_on, color: Colors.amber, size: 20),
                      const SizedBox(width: 6),
                      Text(worker['village'],
                          style: const TextStyle(fontSize: 16, color: Colors.white70)),
                    ],
                  ),

                  const SizedBox(height: 10),

                  Text("Skill: ${worker['skill']}",
                      style: const TextStyle(color: Colors.white, fontSize: 18)),

                  const SizedBox(height: 12),

                  const Text("About",
                      style: TextStyle(color: Colors.white, fontSize: 20, fontWeight: FontWeight.bold)),
                  const SizedBox(height: 6),

                  Text(worker['description'],
                      style: const TextStyle(color: Colors.white70, fontSize: 16)),
                ],
              ),
            ),

            const SizedBox(height: 25),

            Row(
              children: [
                Expanded(
                  child: ElevatedButton.icon(
                    style: ElevatedButton.styleFrom(
                      padding: const EdgeInsets.symmetric(vertical: 14),
                      backgroundColor: Colors.green,
                      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(14)),
                    ),
                    onPressed: () => call(worker['phone']),
                    icon: const Icon(Icons.call),
                    label: const Text("Call", style: TextStyle(fontSize: 18)),
                  ),
                ),

                const SizedBox(width: 10),

                Expanded(
                  child: ElevatedButton.icon(
                    style: ElevatedButton.styleFrom(
                      padding: const EdgeInsets.symmetric(vertical: 14),
                      backgroundColor: Colors.blue,
                      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(14)),
                    ),
                    onPressed: () => message(worker['phone']),
                    icon: const Icon(Icons.message),
                    label: const Text("Message", style: TextStyle(fontSize: 18)),
                  ),
                ),
              ],
            ),

            const SizedBox(height: 40),
          ],
        ),
      ),
    );
  }
}



import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';

class CommonProfileScreen extends StatelessWidget {
  final String name;
  final String phone;
  final String imageUrl;
  final String description;

  const CommonProfileScreen({
    super.key,
    required this.name,
    required this.phone,
    required this.imageUrl,
    required this.description,
  });

  // 📞 Call Function
  Future<void> callUser(String number) async {
    final Uri url = Uri(scheme: "tel", path: number);
    await launchUrl(url);
  }

  // 💬 WhatsApp Message
  Future<void> sendMessage(String number) async {
    final Uri url = Uri.parse("https://wa.me/$number?text=Hello! I need your service.");
    await launchUrl(url);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: const Color(0xff0c0f27),
      appBar: AppBar(
        title: Text(name),
        backgroundColor: Colors.transparent,
        elevation: 0,
      ),

      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            
            CircleAvatar(
              radius: 60,
              backgroundImage: NetworkImage(imageUrl),
            ),

            const SizedBox(height: 20),

            Text(
              name,
              style: const TextStyle(
                  fontSize: 22, color: Colors.white, fontWeight: FontWeight.bold),
            ),

            const SizedBox(height: 10),

            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 20),
              child: Text(
                description,
                textAlign: TextAlign.center,
                style: const TextStyle(color: Colors.white70, fontSize: 16),
              ),
            ),

            const SizedBox(height: 30),

            Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                ElevatedButton.icon(
                  onPressed: () => callUser(phone),
                  icon: const Icon(Icons.call),
                  label: const Text("Call"),
                  style: ElevatedButton.styleFrom(backgroundColor: Colors.green),
                ),
                ElevatedButton.icon(
                  onPressed: () => sendMessage(phone),
                  icon: const Icon(Icons.message),
                  label: const Text("Message"),
                  style: ElevatedButton.styleFrom(backgroundColor: Colors.blue),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}



class UserProfile {
  final String userId;
  final String name;
  final List<String> skills;
  final String experience;
  final String village;
  final String availability;

  UserProfile({
    required this.userId,
    required this.name,
    required this.skills,
    required this.experience,
    required this.village,
    required this.availability,
  });

  Map<String, dynamic> toMap() {
    return {
      "name": name,
      "skills": skills,
      "experience": experience,
      "village": village,
      "availability": availability,
    };
  }

  factory UserProfile.fromMap(Map<String, dynamic> data, String id) {
    return UserProfile(
      userId: id,
      name: data["name"] ?? "",
      skills: List<String>.from(data["skills"] ?? []),
      experience: data["experience"] ?? "",
      village: data["village"] ?? "",
      availability: data["availability"] ?? "",
    );
  }
}


import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';
import '../models/job.dart';

class JobDetailsScreen extends StatelessWidget {
  final Job job;

  const JobDetailsScreen({super.key, required this.job});

  // 📞 Call employer
  Future<void> callNumber(String number) async {
    final Uri url = Uri(scheme: 'tel', path: number);
    if (!await launchUrl(url)) {
      debugPrint("Could not launch call");
    }
  }

  // 💬 WhatsApp apply
  Future<void> openWhatsApp(String number, String message) async {
    final Uri url = Uri.parse("https://wa.me/$number?text=$message");
    if (!await launchUrl(url)) {
      debugPrint("Could not open WhatsApp");
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(job.title),
        elevation: 0,
      ),
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: SingleChildScrollView(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [

                // ⭐ Job Title
                Text(
                  job.title,
                  style: const TextStyle(
                    fontSize: 26,
                    fontWeight: FontWeight.bold,
                  ),
                ),

                const SizedBox(height: 10),

                // 📍 Village / Location
                Row(
                  children: [
                    const Icon(Icons.location_on, color: Colors.red, size: 22),
                    const SizedBox(width: 6),
                    Text(
                      job.village,
                      style: const TextStyle(fontSize: 16),
                    ),
                  ],
                ),

                const SizedBox(height: 10),

                // 💰 Salary
                Row(
                  children: [
                    const Icon(Icons.attach_money, color: Colors.green, size: 22),
                    const SizedBox(width: 6),
                    Text(
                      job.salary,
                      style: const TextStyle(fontSize: 16),
                    ),
                  ],
                ),

                const SizedBox(height: 20),

                // 📄 Description
                const Text(
                  "Job Description",
                  style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 6),
                Text(job.description, style: const TextStyle(fontSize: 16)),

                const SizedBox(height: 30),

                // 🔹 Action Buttons
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                  children: [
                    ElevatedButton.icon(
                      onPressed: () => callNumber(job.phone),
                      icon: const Icon(Icons.call),
                      label: const Text("Call"),
                    ),
                    ElevatedButton.icon(
                      onPressed: () => openWhatsApp(job.phone, "Hello, I'm interested in this job."),
                      icon: const Icon(Icons.message),
                      label: const Text("WhatsApp"),
                    ),
                  ],
                ),

              ],
            ),
          ),
        ),
      ),
    );
  }
}


name: village_jobs
description: A simple village based job finder app.
publish_to: "none"
version: 1.0.0+1

environment:
  sdk: ">=3.3.0 <4.0.0"

dependencies:
  flutter:
    sdk: flutter

  # Icons
  cupertino_icons: ^1.0.6
  font_awesome_flutter: ^10.12.0
  image_picker: ^1.1.2

  # URL launcher
  url_launcher: ^6.2.10
  
  

  # Firebase (Add these only after adding google-services.json)
  firebase_core: ^3.7.0
  cloud_firestore: ^5.5.0
  firebase_auth: ^5.1.4

  # State management
  provider: ^6.1.2
  firebase_storage: ^12.4.10
  shimmer: ^3.0.0
  iconsax: ^0.0.8

dev_dependencies:
  flutter_test:
    sdk: flutter

  flutter_lints: ^4.0.0

flutter:
  uses-material-design: true

// apply_list_screen.dart
import 'package:flutter/material.dart';
import '../models/job.dart';
import '../models/apply_model.dart';
import 'job_details_screen.dart';

/// ApplyListScreen
/// - Shows list of JobApplication (apply_model.dart)
/// - Accepts optional jobsMap to resolve jobId -> Job for showing title & details.
/// - Replace the _mockApplications stream with Firestore stream when integrating.
///
/// Usage from HomeScreen:
/// Navigator.push(context, MaterialPageRoute(
///   builder: (_) => ApplyListScreen(jobsMap: { for (var j in allJobs) j.id: j }),
/// ));
class ApplyListScreen extends StatefulWidget {
  /// Optional map to resolve jobId -> Job for nicer UI.
  final Map<String, Job>? jobsMap;

  const ApplyListScreen({super.key, this.jobsMap});

  @override
  State<ApplyListScreen> createState() => _ApplyListScreenState();
}

class _ApplyListScreenState extends State<ApplyListScreen> {
//////TODO: Replace this with Firebase stream:
  // final Stream<List<JobApplication>> applicationsStream = ...
  // For now: use a mock stream controller / mock data.
  late final Stream<List<JobApplication>> _applicationsStream;

  @override
  void initState() {
    super.initState();

    // Mock data (replace with Firestore query for the logged-in user)
    final mock = <JobApplication>[
      JobApplication(
        applicationId: 'app1',
        jobId: 'job_1',
        workerId: 'worker_123',
        employerId: 'emp_01',
        status: 'pending',
        appliedAt: DateTime.now().subtract(const Duration(days: 1)),
      ),
      JobApplication(
        applicationId: 'app2',
        jobId: 'job_2',
        workerId: 'worker_123',
        employerId: 'emp_02',
        status: 'accepted',
        appliedAt: DateTime.now().subtract(const Duration(days: 3)),
      ),
    ];

    // simple stream that emits mock after short delay
    _applicationsStream = Stream<List<JobApplication>>.periodic(
      const Duration(milliseconds: 300),
      (_) => mock,
    ).asBroadcastStream();
  }

  Future<void> _withdrawApplication(String applicationId) async {
    // TODO: call Firestore to delete or set status = 'withdrawn'
    // Example:
    // await FirebaseFirestore.instance.collection('applications').doc(applicationId).delete();

    // For now: show snackbar
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('Application $applicationId withdrawn (mock).')),
    );

    // Optionally refresh stream / state after deletion in real app
  }

  Widget _statusChip(String status) {
    final lower = status.toLowerCase();
    Color c = Colors.grey;
    if (lower == 'accepted') c = Colors.green;
    if (lower == 'rejected') c = Colors.red;
    if (lower == 'pending') c = Colors.orange;
    if (lower == 'withdrawn') c = Colors.grey.shade600;

    return Chip(
      label: Text(status[0].toUpperCase() + status.substring(1)),
      backgroundColor: c.withOpacity(0.12),
      labelStyle: TextStyle(color: c),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('My Applications'),
      ),
      body: StreamBuilder<List<JobApplication>>(
        stream: _applicationsStream,
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.waiting) {
            return const Center(child: CircularProgressIndicator());
          }

          final apps = snapshot.data ?? [];
          if (apps.isEmpty) {
            return const Center(
              child: Text('You have not applied to any jobs yet.'),
            );
          }

          return ListView.separated(
            padding: const EdgeInsets.all(12),
            itemCount: apps.length,
            separatorBuilder: (_, __) => const SizedBox(height: 8),
            itemBuilder: (context, i) {
              final a = apps[i];
              final resolvedJob = widget.jobsMap != null ? widget.jobsMap![a.jobId] : null;

              final title = resolvedJob?.title ?? 'Job ID: ${a.jobId}';
              final subtitle = resolvedJob != null ? '${resolvedJob.village} • ₹${resolvedJob.salary}' : 'Job ID: ${a.jobId}';

              return Card(
                child: ListTile(
                  contentPadding: const EdgeInsets.symmetric(horizontal: 12, vertical: 10),
                  title: Text(title, style: const TextStyle(fontWeight: FontWeight.w600)),
                  subtitle: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      const SizedBox(height: 6),
                      Text(subtitle),
                      const SizedBox(height: 6),
                      Text('Applied: ${_formatDate(a.appliedAt)}', style: const TextStyle(fontSize: 12)),
                    ],
                  ),
                  trailing: Column(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      _statusChip(a.status),
                      const SizedBox(height: 6),
                      PopupMenuButton<String>(
                        onSelected: (value) async {
                          if (value == 'withdraw') {
                            final ok = await _confirmWithdraw(context);
                            if (ok) await _withdrawApplication(a.applicationId);
                          }
                        },
                        itemBuilder: (_) => const [
                          PopupMenuItem(value: 'withdraw', child: Text('Withdraw')),
                        ],
                      ),
                    ],
                  ),
                  onTap: () {
                    if (resolvedJob != null) {
                      // open job details
                      Navigator.push(
                        context,
                        MaterialPageRoute(builder: (_) => JobDetailsScreen(job: resolvedJob)),
                      );
                    } else {
                      // If job details not available locally, you can fetch from Firestore then open
                      ScaffoldMessenger.of(context).showSnackBar(
                        const SnackBar(content: Text('Job details not available locally.')),
                      );
                    }
                  },
                ),
              );
            },
          );
        },
      ),
    );
  }

  Future<bool> _confirmWithdraw(BuildContext context) async {
    final r = await showDialog<bool>(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('Withdraw Application'),
        content: const Text('Are you sure you want to withdraw this application?'),
        actions: [
          TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('Cancel')),
          ElevatedButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('Withdraw')),
        ],
      ),
    );
    return r ?? false;
  }

  static String _formatDate(DateTime d) {
    return '${d.day.toString().padLeft(2, '0')}-${d.month.toString().padLeft(2, '0')}-${d.year}';
  }
}




class JobApplication {
  final String applicationId;
  final String jobId;
  final String workerId;      // UserProfile uid
  final String employerId;    // Job creator uid
  final String status;        // "pending", "accepted", "rejected"
  final DateTime appliedAt;

  JobApplication({
    required this.applicationId,
    required this.jobId,
    required this.workerId,
    required this.employerId,
    required this.status,
    required this.appliedAt,
  });

  Map<String, dynamic> toMap() {
    return {
      "applicationId": applicationId,
      "jobId": jobId,
      "workerId": workerId,
      "employerId": employerId,
      "status": status,
      "appliedAt": appliedAt.toIso8601String(),
    };
  }

  factory JobApplication.fromMap(Map<String, dynamic> map) {
    return JobApplication(
      applicationId: map["applicationId"] ?? "",
      jobId: map["jobId"] ?? "",
      workerId: map["workerId"] ?? "",
      employerId: map["employerId"] ?? "",
      status: map["status"] ?? "pending",
      appliedAt: DateTime.tryParse(map["appliedAt"] ?? "") ?? DateTime.now(),
    );
  }
}


import 'package:flutter/material.dart';
import 'dart:ui';

import 'home_screen.dart';
import 'add_job_screen.dart';
import 'profile_screen.dart';
import 'worker_list_screen.dart';
import 'add_worker_screen.dart';

class MainPage extends StatefulWidget {
  final String userId;

  const MainPage({super.key, required this.userId});

  @override
  State<MainPage> createState() => _MainPageState();
}

class _MainPageState extends State<MainPage> {
  int index = 0;

  @override
  Widget build(BuildContext context) {
    final screens = [
      HomeScreen(),
      WorkerListScreen(category: "All"), // Default "All" category
      const AddJobScreen(),
      const AddWorkerScreen(),
      ProfileScreen(currentUserId: widget.userId),
    ];

    return Scaffold(
      extendBody: true,
      body: screens[index],
      bottomNavigationBar: Container(
        decoration: BoxDecoration(
          borderRadius: const BorderRadius.only(
            topLeft: Radius.circular(28),
            topRight: Radius.circular(28),
          ),
          boxShadow: [
            BoxShadow(
              color: Colors.purple.withOpacity(0.35),
              blurRadius: 25,
              spreadRadius: 4,
            ),
          ],
        ),
        child: ClipRRect(
          borderRadius: const BorderRadius.only(
            topLeft: Radius.circular(28),
            topRight: Radius.circular(28),
          ),
          child: BackdropFilter(
            filter: ImageFilter.blur(sigmaX: 18, sigmaY: 18),
            child: BottomNavigationBar(
              type: BottomNavigationBarType.fixed,
              backgroundColor: Colors.white.withOpacity(0.10),
              elevation: 0,
              currentIndex: index,
              selectedItemColor: Colors.amberAccent,
              unselectedItemColor: Colors.white70,
              onTap: (i) => setState(() => index = i),
              items: const [
                BottomNavigationBarItem(
                  icon: Icon(Icons.home_rounded, size: 30),
                  label: "Home",
                ),
                BottomNavigationBarItem(
                  icon: Icon(Icons.group_rounded, size: 28),
                  label: "Workers",
                ),
                BottomNavigationBarItem(
                  icon: Icon(Icons.add_box_rounded, size: 32),
                  label: "Add Job",
                ),
                BottomNavigationBarItem(
                  icon: Icon(Icons.person_add_rounded, size: 28),
                  label: "Add Worker",
                ),
                BottomNavigationBarItem(
                  icon: Icon(Icons.person_rounded, size: 28),
                  label: "You",
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}



import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_storage/firebase_storage.dart';
import 'worker_profile_screen.dart';
class AddWorkerScreen extends StatefulWidget {
  const AddWorkerScreen({super.key});

  @override
  State<AddWorkerScreen> createState() => _AddWorkerScreenState();
}

class _AddWorkerScreenState extends State<AddWorkerScreen> {
  String? selectedCategory;
  String? selectedSubCategory;

  final name = TextEditingController();
  final village = TextEditingController();
  final phone = TextEditingController();
  final description = TextEditingController();
  File? image;
  bool loading = false;

  final categories = {
    "Electrician": ["Home Wiring", "Repair", "Appliances"],
    "Plumber": ["Pipe Fitting", "Motor Repair", "Bathroom Work"],
    "Carpenter": ["Furniture", "Wood Work"],
    "Mechanic": ["Bike", "Car", "Tractor"],
  };

  Future pickImage() async {
    final picked = await ImagePicker().pickImage(source: ImageSource.gallery);
    if (picked == null) return;
    setState(() => image = File(picked.path));
  }

  Future<void> postWorker() async {
  if (image == null ||
      selectedCategory == null ||
      selectedSubCategory == null ||
      name.text.isEmpty ||
      village.text.isEmpty ||
      phone.text.isEmpty) {
    return;
  }

  setState(() => loading = true);

  final ref = FirebaseStorage.instance
      .ref()
      .child("workers/${DateTime.now().millisecondsSinceEpoch}.jpg");

  await ref.putFile(image!);
  final url = await ref.getDownloadURL();

  DocumentReference workerDoc =
      await FirebaseFirestore.instance.collection("workers").add({
    "name": name.text,
    "village": village.text,
    "phone": phone.text,
    "description": description.text,
    "category": selectedCategory,
    "subcategory": selectedSubCategory,
    "imageUrl": url,
    "timestamp": FieldValue.serverTimestamp(),
  });

  final workerSnapshot = await workerDoc.get();

  setState(() => loading = false);

  Navigator.pushReplacement(
    // ignore: use_build_context_synchronously
    context,
    MaterialPageRoute(
      builder: (_) => WorkerProfileScreen(worker: workerSnapshot.data() as Map<String, dynamic>),
    ),
  );
}


  @override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: const Text("Add Worker"),
      backgroundColor: Colors.purple,
    ),

    body: Stack(
      children: [
        SingleChildScrollView(
          padding: const EdgeInsets.fromLTRB(16, 16, 16, 100),
          child: Column(
            children: [
              GestureDetector(
                onTap: pickImage,
                child: Container(
                  height: 180,
                  width: double.infinity,
                  decoration: BoxDecoration(
                    borderRadius: BorderRadius.circular(15),
                    color: Colors.grey.shade300,
                    image: image != null
                        ? DecorationImage(
                            image: FileImage(image!),
                            fit: BoxFit.cover,
                          )
                        : null,
                  ),
                  child: image == null
                      ? const Center(
                          child: Icon(Icons.camera_alt, size: 50, color: Colors.black54),
                        )
                      : null,
                ),
              ),
              const SizedBox(height: 18),

              DropdownButtonFormField<String>(
                decoration: const InputDecoration(
                    labelText: "Category", border: OutlineInputBorder()),
                initialValue: selectedCategory,
                items: categories.keys
                    .map((c) => DropdownMenuItem(value: c, child: Text(c)))
                    .toList(),
                onChanged: (v) => setState(() {
                  selectedCategory = v;
                  selectedSubCategory = null;
                }),
              ),
              const SizedBox(height: 10),

              DropdownButtonFormField<String>(
                decoration: const InputDecoration(
                    labelText: "Sub Category", border: OutlineInputBorder()),
                initialValue: selectedSubCategory,
                items: selectedCategory == null
                    ? []
                    : categories[selectedCategory]!
                        .map((e) => DropdownMenuItem(value: e, child: Text(e)))
                        .toList(),
                onChanged: (v) => setState(() => selectedSubCategory = v),
              ),
              const SizedBox(height: 10),

              TextField(
                controller: name,
                decoration: const InputDecoration(labelText: "Worker Name", border: OutlineInputBorder()),
              ),
              const SizedBox(height: 10),

              TextField(
                controller: village,
                decoration: const InputDecoration(labelText: "Village", border: OutlineInputBorder()),
              ),
              const SizedBox(height: 10),

              TextField(
                controller: phone,
                keyboardType: TextInputType.phone,
                decoration: const InputDecoration(labelText: "Phone", border: OutlineInputBorder()),
              ),
              const SizedBox(height: 10),

              TextField(
                controller: description,
                maxLines: 3,
                decoration: const InputDecoration(labelText: "Description", border: OutlineInputBorder()),
              ),
            ],
          ),
        ),

        Positioned(
          bottom: 10,
          left: 16,
          right: 16,
          child: ElevatedButton(
            onPressed: loading ? null : postWorker,
            style: ElevatedButton.styleFrom(
              padding: const EdgeInsets.symmetric(vertical: 15),
              backgroundColor: Colors.purple,
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(15),
              ),
            ),
            child: const Text("POST WORKER", style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
          ),
        ),

        if (loading)
          Container(
            color: Colors.black45,
            child: const Center(child: CircularProgressIndicator(color: Colors.white)),
          ),
      ],
    ),
  );
}
}



import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/user_profile.dart';

class ProfileScreen extends StatefulWidget {
  final String currentUserId;

  const ProfileScreen({super.key, required this.currentUserId});

  @override
  State<ProfileScreen> createState() => _ProfileScreenState();
}

class _ProfileScreenState extends State<ProfileScreen> {
  UserProfile? user;
  bool isEditing = false;
  bool isLoading = true;

  File? profileImageFile;

  late TextEditingController nameCtrl;
  late TextEditingController skillsCtrl;
  late TextEditingController expCtrl;
  late TextEditingController villageCtrl;
  late TextEditingController availableCtrl;

  final FirebaseFirestore firestore = FirebaseFirestore.instance;

  @override
  void initState() {
    super.initState();
    fetchUserProfile();
  }

  Future pickImage() async {
    final picked = await ImagePicker().pickImage(
      source: ImageSource.gallery,
      imageQuality: 70,
    );

    if (picked != null) {
      setState(() => profileImageFile = File(picked.path));
    }
  }

  Future<void> fetchUserProfile() async {
    DocumentSnapshot doc =
        await firestore.collection("users").doc(widget.currentUserId).get();

    if (doc.exists) {
      user = UserProfile.fromMap(doc.data() as Map<String, dynamic>, doc.id);
    } else {
      user = UserProfile(
        userId: widget.currentUserId,
        name: "",
        skills: [],
        experience: "",
        village: "",
        availability: "",
      );
      await firestore.collection("users").doc(widget.currentUserId).set(user!.toMap());
    }

    nameCtrl = TextEditingController(text: user!.name);
    skillsCtrl = TextEditingController(text: user!.skills.join(", "));
    expCtrl = TextEditingController(text: user!.experience);
    villageCtrl = TextEditingController(text: user!.village);
    availableCtrl = TextEditingController(text: user!.availability);

    setState(() => isLoading = false);
  }

  Future<void> saveProfile() async {
    user = UserProfile(
      userId: user!.userId,
      name: nameCtrl.text.trim(),
      skills: skillsCtrl.text.split(",").map((s) => s.trim()).toList(),
      experience: expCtrl.text.trim(),
      village: villageCtrl.text.trim(),
      availability: availableCtrl.text.trim(),
    );

    await firestore.collection("users").doc(user!.userId).set(user!.toMap());

    setState(() => isEditing = false);
    ScaffoldMessenger.of(context)
        .showSnackBar(const SnackBar(content: Text("Profile Updated Successfully")));
  }

  /// Label
  Widget _label(String text) => Padding(
        padding: const EdgeInsets.only(bottom: 6),
        child: Text(
          text,
          style: const TextStyle(
            fontSize: 16,
            fontWeight: FontWeight.w700,
            color: Colors.black87,
          ),
        ),
      );

  Widget _value(String text) => Text(
        text.isEmpty ? "Not added" : text,
        textAlign: TextAlign.center,
        style: const TextStyle(fontSize: 16, color: Colors.black87),
      );

  Widget _field(String label, TextEditingController c, {int maxLines = 1}) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.center,
      children: [
        _label(label),
        TextField(
          controller: c,
          maxLines: maxLines,
          textAlign: TextAlign.center,
          decoration: InputDecoration(
            filled: true,
            fillColor: Colors.grey.shade100,
            border: OutlineInputBorder(borderRadius: BorderRadius.circular(16)),
          ),
        ),
        const SizedBox(height: 18),
      ],
    );
  }

  @override
  Widget build(BuildContext context) {
    if (isLoading) return const Center(child: CircularProgressIndicator());

    final readMode = Column(
      crossAxisAlignment: CrossAxisAlignment.center,
      children: [
        _label("👤 Name"),
        _value(user!.name),
        const SizedBox(height: 18),

        _label("🛠 Skills"),
        _value(user!.skills.join(", ")),
        const SizedBox(height: 18),

        _label("⭐ Experience"),
        _value(user!.experience),
        const SizedBox(height: 18),

        _label("📍 Village / Location"),
        _value(user!.village),
        const SizedBox(height: 18),

        _label("⏳ Availability"),
        _value(user!.availability),
      ],
    );

    final editMode = Column(
      crossAxisAlignment: CrossAxisAlignment.center,
      children: [
        _field("👤 Name", nameCtrl),
        _field("🛠 Skills (comma separated)", skillsCtrl),
        _field("⭐ Experience", expCtrl, maxLines: 2),
        _field("📍 Village / Location", villageCtrl),
        _field("⏳ Availability", availableCtrl),
      ],
    );

    return Scaffold(
      backgroundColor: const Color(0xff0f1328),
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(20),
          child: Column(
            children: [
              const SizedBox(height: 12),

              /// Profile Header Card
              Container(
                padding: const EdgeInsets.symmetric(vertical: 28, horizontal: 22),
                decoration: BoxDecoration(
                  borderRadius: BorderRadius.circular(30),
                  gradient: const LinearGradient(
                    colors: [Color(0xff6a11cb), Color(0xff2575fc)],
                    begin: Alignment.topLeft,
                    end: Alignment.bottomRight,
                  ),
                  boxShadow: [
                    BoxShadow(
                        color: Colors.blueAccent.withOpacity(0.35),
                        blurRadius: 16,
                        spreadRadius: 2),
                  ],
                ),
                child: Column(
                  children: [
                    GestureDetector(
                      onTap: () => isEditing ? pickImage() : null,
                      child: Container(
                        padding: const EdgeInsets.all(4),
                        decoration: BoxDecoration(
                          shape: BoxShape.circle,
                          gradient: const LinearGradient(colors: [Colors.white, Colors.amber]),
                        ),
                        child: CircleAvatar(
                          radius: 60,
                          backgroundImage: profileImageFile != null
                              ? FileImage(profileImageFile!)
                              : null,
                          backgroundColor: Colors.white12,
                          child: profileImageFile == null
                              ? const Icon(Icons.person, size: 65, color: Colors.white)
                              : null,
                        ),
                      ),
                    ),
                    const SizedBox(height: 15),

                    Text(
                      user!.name.isEmpty ? "Your Name" : user!.name,
                      style:
                          const TextStyle(color: Colors.white, fontSize: 28, fontWeight: FontWeight.bold),
                    ),

                    const SizedBox(height: 6),

                    Text(
                      user!.village.isEmpty ? "Village / Location" : user!.village,
                      style: const TextStyle(color: Colors.white70, fontSize: 17),
                    ),
                  ],
                ),
              ),

              const SizedBox(height: 24),

              /// White Info Card
              Container(
                width: double.infinity,
                padding: const EdgeInsets.all(22),
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(24),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.18),
                      blurRadius: 18,
                      offset: const Offset(0, 4),
                    ),
                  ],
                ),
                child: isEditing ? editMode : readMode,
              ),

              const SizedBox(height: 26),

              ElevatedButton(
                onPressed: () =>
                    isEditing ? saveProfile() : setState(() => isEditing = true),
                style: ElevatedButton.styleFrom(
                  padding: const EdgeInsets.symmetric(horizontal: 40, vertical: 15),
                  backgroundColor: isEditing ? Colors.green : Colors.deepPurple,
                  shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(14)),
                ),
                child: Text(
                  isEditing ? "Save Changes" : "Edit Profile",
                  style: const TextStyle(fontSize: 18, fontWeight: FontWeight.w600),
                ),
              ),

              const SizedBox(height: 40),
            ],
          ),
        ),
      ),
    );
  }
}



import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/job.dart';

class JobService {
  final jobRef = FirebaseFirestore.instance.collection("jobs");

  Future<void> addJob(Job job) async {
    await jobRef.doc(job.id).set(job.toMap());
  }

  Stream<List<Job>> getAllJobs() {
    return jobRef.snapshots().map((snapshot) {
    return snapshot.docs.map((doc) => Job.fromDoc(doc)).toList().cast<Job>();
    });
  }
}



import 'package:flutter/material.dart';
import 'login_page.dart';

class WelcomePage extends StatelessWidget {
  const WelcomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        width: double.infinity,
        decoration: const BoxDecoration(
          gradient: LinearGradient(
            colors: [Color(0xff3A7BD5), Color(0xff00d2ff)],
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
          ),
        ),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text(
              "Village Jobs",
              style: TextStyle(
                fontSize: 42,
                fontWeight: FontWeight.bold,
                color: Colors.white,
              ),
            ),

            const SizedBox(height: 10),

            const Text(
              "Find Work • Hire Workers\nNear Your Village",
              textAlign: TextAlign.center,
              style: TextStyle(
                fontSize: 18,
                color: Colors.white70,
              ),
            ),

            const SizedBox(height: 40),

            ElevatedButton(
              style: ElevatedButton.styleFrom(
                backgroundColor: Colors.white,
                foregroundColor: Colors.blue,
                padding: const EdgeInsets.symmetric(
                    horizontal: 40, vertical: 15),
                shape: RoundedRectangleBorder(
                  borderRadius: BorderRadius.circular(25),
                ),
              ),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (_) => const LoginPage()),
                );
              },
              child: const Text(
                "Get Started",
                style: TextStyle(
                  fontSize: 18,
                  fontWeight: FontWeight.bold,
                ),
              ),
            )
          ],
        ),
      ),
    );
  }
}



import 'package:flutter/material.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'main_page.dart';
import 'sineup_screen.dart';

class LoginPage extends StatefulWidget {
  const LoginPage({Key? key}) : super(key: key);

  @override
  _LoginPageState createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {
  final email = TextEditingController();
  final pass = TextEditingController();
  bool loading = false;

  Future<void> login() async {
    setState(() => loading = true);

    try {
      final userCred = await FirebaseAuth.instance.signInWithEmailAndPassword(
        email: email.text.trim(),
        password: pass.text.trim(),
      );

      final uid = userCred.user!.uid;

      Navigator.pushReplacement(
        context,
        MaterialPageRoute(builder: (_) => MainPage(userId: uid)),
      );
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(e.toString())),
      );
    }

    setState(() => loading = false);
  }

  @override
  void dispose() {
    email.dispose();
    pass.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        width: double.infinity,
        decoration: const BoxDecoration(
          gradient: LinearGradient(
            colors: [
              Color(0xff3A7BD5),
              Color(0xff00d2ff),
            ],
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
          ),
        ),
        child: Center(
          child: SingleChildScrollView(
            padding: const EdgeInsets.all(24),
            child: Column(
              children: [
                const Text(
                  "Welcome Back",
                  style: TextStyle(
                    fontSize: 34,
                    fontWeight: FontWeight.bold,
                    color: Colors.white,
                  ),
                ),
                const SizedBox(height: 10),
                const Text(
                  "Login to continue",
                  style: TextStyle(fontSize: 16, color: Colors.white70),
                ),
                const SizedBox(height: 40),
                // Glass Card
                Container(
                  padding: const EdgeInsets.all(20),
                  decoration: BoxDecoration(
                    color: Colors.white.withOpacity(0.15),
                    borderRadius: BorderRadius.circular(25),
                    border: Border.all(color: Colors.white.withOpacity(0.3)),
                    boxShadow: [
                      BoxShadow(
                        color: Colors.black.withOpacity(0.2),
                        blurRadius: 10,
                      )
                    ],
                  ),
                  child: Column(
                    children: [
                      TextField(
                        controller: email,
                        style: const TextStyle(color: Colors.white),
                        decoration: InputDecoration(
                          hintText: "Email",
                          hintStyle: const TextStyle(color: Colors.white70),
                          prefixIcon:
                              const Icon(Icons.email, color: Colors.white),
                          enabledBorder: OutlineInputBorder(
                            borderSide:
                                const BorderSide(color: Colors.white60),
                            borderRadius: BorderRadius.circular(15),
                          ),
                          focusedBorder: OutlineInputBorder(
                            borderSide:
                                const BorderSide(color: Colors.white),
                            borderRadius: BorderRadius.circular(15),
                          ),
                        ),
                      ),
                      const SizedBox(height: 16),
                      TextField(
                        controller: pass,
                        obscureText: true,
                        style: const TextStyle(color: Colors.white),
                        decoration: InputDecoration(
                          hintText: "Password",
                          hintStyle: const TextStyle(color: Colors.white70),
                          prefixIcon:
                              const Icon(Icons.lock, color: Colors.white),
                          enabledBorder: OutlineInputBorder(
                            borderSide:
                                const BorderSide(color: Colors.white60),
                            borderRadius: BorderRadius.circular(15),
                          ),
                          focusedBorder: OutlineInputBorder(
                            borderSide:
                                const BorderSide(color: Colors.white),
                            borderRadius: BorderRadius.circular(15),
                          ),
                        ),
                      ),
                      const SizedBox(height: 25),
                      ElevatedButton(
                        style: ElevatedButton.styleFrom(
                          backgroundColor: Colors.white,
                          foregroundColor: Colors.blue,
                          minimumSize: const Size(double.infinity, 55),
                          shape: RoundedRectangleBorder(
                            borderRadius: BorderRadius.circular(15),
                          ),
                        ),
                        onPressed: loading ? null : login,
                        child: loading
                            ? const CircularProgressIndicator()
                            : const Text(
                                "Login",
                                style: TextStyle(
                                    fontSize: 18, fontWeight: FontWeight.bold),
                              ),
                      ),
                    ],
                  ),
                ),
                const SizedBox(height: 20),
                TextButton(
                  onPressed: () {
                    Navigator.pushReplacement(
                      context,
                      MaterialPageRoute(builder: (_) => const SignupScreen()),
                    );
                  },
                  child: const Text(
                    "Create a new account",
                    style: TextStyle(color: Colors.white),
                  ),
                )
              ],
            ),
          ),
        ),
      ),
    );
  }
}


import 'package:flutter/material.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'main_page.dart';

class SignupScreen extends StatefulWidget {
  const SignupScreen({super.key});

  @override
  State<SignupScreen> createState() => _SignupScreenState();
}

class _SignupScreenState extends State<SignupScreen> {
  final emailCtrl = TextEditingController();
  final passCtrl = TextEditingController();
  final confirmPassCtrl = TextEditingController();

  final FirebaseAuth _auth = FirebaseAuth.instance;
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;

  bool loading = false;

  Future<void> signup() async {
    if (passCtrl.text.trim() != confirmPassCtrl.text.trim()) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text("Passwords do not match!")),
      );
      return;
    }

    setState(() => loading = true);

    try {
      final userCred = await _auth.createUserWithEmailAndPassword(
        email: emailCtrl.text.trim(),
        password: passCtrl.text.trim(),
      );

      final uid = userCred.user!.uid;

      // Create default/empty profile document for the user
      await _firestore.collection('users').doc(uid).set({
        'name': '',
        'skills': <String>[],
        'experience': '',
        'village': '',
        'availability': '',
        'email': emailCtrl.text.trim(),
        'createdAt': FieldValue.serverTimestamp(),
      }, SetOptions(merge: true));

      // Navigate to MainPage and pass the uid
      Navigator.pushReplacement(
        context,
        MaterialPageRoute(builder: (_) => MainPage(userId: uid)),
      );
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text("Signup Failed: $e")),
      );
    }

    setState(() => loading = false);
  }

  @override
  void dispose() {
    emailCtrl.dispose();
    passCtrl.dispose();
    confirmPassCtrl.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.green.shade50,
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(24),
          child: Column(
            children: [
              const SizedBox(height: 20),
              Icon(Icons.person_add, size: 100, color: Colors.green.shade700),
              const SizedBox(height: 20),
              const Text(
                "Create Account",
                style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
              ),
              const SizedBox(height: 40),
              TextField(
                controller: emailCtrl,
                decoration: InputDecoration(
                  label: const Text("Email"),
                  border: OutlineInputBorder(
                    borderRadius: BorderRadius.circular(12),
                  ),
                ),
                keyboardType: TextInputType.emailAddress,
              ),
              const SizedBox(height: 20),
              TextField(
                controller: passCtrl,
                obscureText: true,
                decoration: InputDecoration(
                  label: const Text("Password"),
                  border: OutlineInputBorder(
                    borderRadius: BorderRadius.circular(12),
                  ),
                ),
              ),
              const SizedBox(height: 20),
              TextField(
                controller: confirmPassCtrl,
                obscureText: true,
                decoration: InputDecoration(
                  label: const Text("Confirm Password"),
                  border: OutlineInputBorder(
                    borderRadius: BorderRadius.circular(12),
                  ),
                ),
              ),
              const SizedBox(height: 30),
              ElevatedButton(
                style: ElevatedButton.styleFrom(
                  minimumSize: const Size(double.infinity, 50),
                  backgroundColor: Colors.green.shade700,
                  shape: RoundedRectangleBorder(
                    borderRadius: BorderRadius.circular(14),
                  ),
                ),
                onPressed: loading ? null : signup,
                child: loading
                    ? const CircularProgressIndicator(color: Colors.white)
                    : const Text("Sign Up", style: TextStyle(fontSize: 18)),
              ),
              const SizedBox(height: 20),
              InkWell(
                onTap: () {
                  Navigator.pushReplacementNamed(context, "/login");
                },
                child: const Text(
                  "Already have an account? Login",
                  style: TextStyle(
                      color: Colors.green,
                      fontWeight: FontWeight.w600,
                      fontSize: 16),
                ),
              )
            ],
          ),
        ),
      ),
    );
  }
}


import 'package:cloud_firestore/cloud_firestore.dart';

class Job {
  final String id;
  final String title;
  final String description;
  final String jobType;   // add
  final String salary;
  final String duration;  // add
  final String location;  // add
  final bool food;        // add
  final bool stay;        // add
  final String date;      // add
  final String phone;
  final String village;     // optional, WhatsApp / call
  final String work;
  Job({
    required this.id,
    required this.title,
    required this.description,
    required this.jobType,
    required this.salary,
    required this.duration,
    required this.location,
    required this.food,
    required this.stay,
    required this.date,
    this.phone = '', 
    this.village = '',
    required this.work,   // default empty
  });

  // Convert Job to map for Firebase
  Map<String, dynamic> toMap() {
    return {
      "id": id,
      "title": title,
      "description": description,
      "jobType": jobType,
      "salary": salary,
      "duration": duration,
      "location": location,
      "food": food,
      "stay": stay,
      "date": date,
      "phone": phone,
      "village":village,
    };
  }

  // Create Job from Firestore map
  factory Job.fromMap(Map<String, dynamic> data, String id) {
    return Job(
      id: id,
      title: data['title'],
      description: data['description'],
      jobType: data['jobType'],
      salary: data['salary'],
      duration: data['duration'],
      location: data['location'],
      food: data['food'] ?? false,
      stay: data['stay'] ?? false,
      date: data['date'],
      phone: data['phone'] ?? '',
      village: data['village'] ?? '',
      work: data['work'] ?? '',
    );
  }

  // From DocumentSnapshot
  factory Job.fromDoc(DocumentSnapshot doc) {
    final data = doc.data() as Map<String, dynamic>;
    return Job.fromMap(data, doc.id);
  }
}


import 'package:flutter/material.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_auth/firebase_auth.dart';

class AddJobScreen extends StatefulWidget {
  const AddJobScreen({super.key});

  @override
  State<AddJobScreen> createState() => _AddJobScreenState();
}

class _AddJobScreenState extends State<AddJobScreen> {
  final jobTitleController = TextEditingController();
  final jobDescController = TextEditingController();
  final jobSalaryController = TextEditingController();
  bool isLoading = false;

  Future<void> postJob() async {
    if (jobTitleController.text.isEmpty ||
        jobDescController.text.isEmpty ||
        jobSalaryController.text.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text("Please fill all fields")),
      );
      return;
    }

    setState(() => isLoading = true);

    try {
      final uid = FirebaseAuth.instance.currentUser?.uid ?? "unknown";

      await FirebaseFirestore.instance.collection("jobs").add({
        "title": jobTitleController.text.trim(),
        "description": jobDescController.text.trim(),
        "salary": jobSalaryController.text.trim(),
        "postedBy": uid,
        "timestamp": DateTime.now(),
      });

      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text("Job Posted Successfully!")),
      );

      Navigator.pop(context);

    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text("Error: $e")),
      );
    }

    setState(() => isLoading = false);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      extendBodyBehindAppBar: true,
      appBar: AppBar(
        backgroundColor: Colors.transparent,
        elevation: 0,
        title: const Text(
          "Post a Job",
          style: TextStyle(fontWeight: FontWeight.bold, fontSize: 22),
        ),
      ),

      body: Container(
        decoration: const BoxDecoration(
          gradient: LinearGradient(
            colors: [Color(0xff0c0f27), Color(0xff1b214f), Color(0xff2e386b)],
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
          ),
        ),

        child: SingleChildScrollView(
          padding: const EdgeInsets.fromLTRB(20, 100, 20, 20),
          child: Column(
            children: [
              buildInputField("Job Title", jobTitleController),
              const SizedBox(height: 15),

              buildInputField("Job Description", jobDescController, maxLines: 3),
              const SizedBox(height: 15),

              buildInputField("Salary", jobSalaryController,
                  keyboardType: TextInputType.number),
              const SizedBox(height: 35),

              isLoading
                  ? const CircularProgressIndicator(color: Colors.white)
                  : GestureDetector(
                      onTap: postJob,
                      child: Container(
                        width: double.infinity,
                        padding: const EdgeInsets.symmetric(vertical: 16),
                        decoration: BoxDecoration(
                          color: Colors.amber,
                          borderRadius: BorderRadius.circular(20),
                          boxShadow: [
                            BoxShadow(
                              color: Colors.amber.withOpacity(0.5),
                              blurRadius: 15,
                              offset: const Offset(0, 5),
                            ),
                          ],
                        ),
                        child: const Center(
                          child: Text(
                            "Post Job",
                            style: TextStyle(
                              color: Colors.black,
                              fontSize: 18,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                        ),
                      ),
                    ),
            ],
          ),
        ),
      ),
    );
  }

  Widget buildInputField(String label, TextEditingController controller,
      {int maxLines = 1, TextInputType keyboardType = TextInputType.text}) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 15),
      decoration: BoxDecoration(
        color: Colors.white.withOpacity(0.09),
        borderRadius: BorderRadius.circular(15),
        border: Border.all(color: Colors.white24),
      ),
      child: TextField(
        controller: controller,
        maxLines: maxLines,
        keyboardType: keyboardType,
        style: const TextStyle(color: Colors.white),
        decoration: InputDecoration(
          labelText: label,
          labelStyle: const TextStyle(color: Colors.white70),
          border: InputBorder.none,
        ),
      ),
    );
  }
}




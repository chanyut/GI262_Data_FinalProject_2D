# สรุปโครงการ (Summary)

- มีระบบ Map generation, Player movement, Monster AI (basic) และระบบ Win/Lose แต่มีจุดที่ควรปรับปรุงเพื่อความปลอดภัยและความทนทานของโค้ด

## Code Quality Review (การประเมินคุณภาพโค้ด)

- **File:** `Assets/Scripts/Final/Character.cs` — **Issue:** ไม่มีการตรวจสอบค่าที่มาจากภายนอกที่อาจไม่ถูกกำหนด (เช่น `HealthBarUI` ถูกตรวจสอบก่อนใช้ แต่ `Health`/`Damage` ถูก clamp เท่านั้น). **Recommendation:** ดีแล้วที่มี null guard check บน `HealthBarUI` — ยังคงแนะนำให้ใช้ `SerializeField` กับ private field หรือเพิ่ม comment ระบุขอบเขตค่าที่คาดหวัง

- **File:** `Assets/Scripts/Final/Ninja.cs` — **Location:** method `Attack()` / `SpawnNewObject()` — **Issue:** เรียก `Destroy(monster.gameObject)` ก่อนนำ `monster.transform.position` ไปใช้ใน `SpawnNewObject` (จริงโค้ดเรียก `SpawnNewObject(monster.transform.position)` ก่อน `nearbyMonster.Remove` แต่ตำแหน่งอาจเข้าถึง component หลังจาก Destroy แนะนำเก็บตำแหน่งก่อนเรียก Destroy เพื่อความปลอดภัย). **Recommendation:** เก็บ `Vector3 pos = monster.transform.position;` ก่อน `Destroy(...)` แล้วส่ง `pos` ให้ `SpawnNewObject` เพื่อหลีกเลี่ยงการอ่านข้อมูลของ GameObject ที่ถูกทำลาย

- **File:** `Assets/Scripts/Final/Controller/PlayerController.cs` — **Location:** `TryMove()` — **Issue:** OverlapBox ใช้ `LayerMask.GetMask("Wall")` โดยตรงซึ่งโอเค แต่ค่าขนาด hard-coded `new Vector2(0.8f,0.8f)` อาจไม่สอดคล้องกับ `gridSize` ในบาง prefab. **Recommendation:** ทำให้ค่าการตรวจสอบชนิดนี้ configurable (เช่น expose collider size) หรือคำนวณจาก `gridSize` เพื่อให้ code robust มากขึ้นครับ

- **File:** `Assets/Scripts/Final/CameraFollow.cs` — **Location:** `FixedUpdate()` — **Issue:** ทุกเฟรมเรียก `Target.GetComponent<Rigidbody2D()` โดยตรงซึ่งค่อนข้างเปลื่องโดยใช่เหตุ และไม่ได้ตรวจสอบว่าค่า `Rigidbody2D` มีจริงหรือไม่ก่อนเข้าถึง `velocity`. **Recommendation:** cache `Rigidbody2D` ของ Target หรือตรวจสอบ `Target` และ `GetComponent` ให้ปลอดภัยก่อนใช้งาน

- **File:** `Assets/Scripts/Final/Map Generator/MapGenerator.cs` — **Issue:** มี `public static object Instance { get; internal set; }` แบบไม่สอดคล้องกับ singleton pattern (ไม่ถูกกำหนดค่า) — อาจทำให้คนคาดหวัง Singleton แล้วเกิดปัญหา. **Recommendation:** เอาออกหรือทำให้เป็น `public static MapGenerator Instance` และกำหนดค่าใน `Awake()` ถ้าต้องการ Singleton

## Data Structure Analysis (การวิเคราะห์การใช้ Data Structures)

- **HashSet<GameObject> (nearbyMonster / nearbyNinja)**: ใช้ใน `Ninja.cs`, `Goblin.cs`, `Shark.cs`, `Skeleton.cs`, `Mushroom.cs` เพื่อเก็บ object ที่อยู่ใน trigger zone — เหมาะสมเมื่อค่าจะถูกเพิ่ม/ลบบ่อยและต้องการ membership test ที่เร็ว (O(1)).
  - **Assessment:** การเลือก `HashSet` เหมาะสมสำหรับการป้องกัน duplicate และ membership check แต่ต้องจัดการกรณี GameObject ถูก Destroy (stale references). ควร cleanup ก่อน iteration
- **List<GameObject> (temporary lists for iteration)**: โค้ดมักแปลง `HashSet` เป็น `List` ก่อน iteration (เช่น `new List<GameObject>(nearbyNinja)`) — ทำให้ปลอดภัยจากการแก้ไข collection ในขณะ iterate. ดีแล้ว
- **2D array `GameObject[,]` (mapData)**: ใช้ใน `MapGenerator` เพื่อเก็บข้อมูล grid ของ tile — เหมาะสมและเป็นตัวแทนโครงสร้าง grid ที่มีประสิทธิภาพสำหรับการเข้าถึงแบบ O(1) ตาม index
- **Primitive values and fields**: `int`, `float` ใช้สำหรับ timing, counts, grid sizes — เลือกเหมาะสม

สรุปคะแนนเชิง data-structure: ใช้ structures ที่สอดคล้องกับปัญหา (HashSet สำหรับ membership, 2D array สำหรับ grid). แนะนำการทำ cleanup และการจัดการค่าที่เป็น null เพื่อความถูกต้องสูงขึ้น

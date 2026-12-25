**Object Pool** (hay kỹ thuật _Object Pooling_) là một mẫu thiết kế (_design pattern_) giúp tối ưu hiệu năng trong Unity bằng cách **tái sử dụng** các GameObject thay vì liên tục tạo mới (`Instantiate`) và hủy bỏ (`Destroy`) chúng trong quá trình game chạy.

### Tại sao cần dùng Object Pool?

Trong Unity, việc gọi `Instantiate()` và `Destroy()` liên tục (đặc biệt với các đối tượng xuất hiện với số lượng lớn như đạn bắn, hiệu ứng cháy nổ, kẻ địch, đồng xu...) sẽ gây ra hai vấn đề lớn:

1. **Tốn CPU:** Cấp phát và giải phóng bộ nhớ liên tục làm giảm FPS.
    
2. **Giật lag (Spike/Stutter):** Khi gọi `Destroy()`, bộ nhớ rác sinh ra và buộc _Garbage Collector (GC)_ của C# phải chạy để dọn dẹp. Quá trình này có thể làm game bị khựng lại trong tích tắc.
    

### Nguyên lý hoạt động

Thay vì xóa đi khi không dùng nữa, bạn quản lý các đối tượng trong một "hồ chứa" (thường là một `Queue` hoặc `List`):

1. **Khởi tạo trước (Pre-warm):** Khi bắt đầu màn chơi, tạo sẵn một số lượng đối tượng nhất định (ví dụ: 50 viên đạn) và tắt chúng đi (`SetActive(false)`).
    
2. **Lấy ra dùng (Get/Spawn):** Khi cần bắn đạn, lấy 1 viên đang tắt trong hồ, đặt lại vị trí/trạng thái và bật nó lên (`SetActive(true)`).
    
3. **Trả về hồ (Release/Return):** Khi viên đạn bay trúng mục tiêu hoặc ra khỏi màn hình, thay vì gọi `Destroy()`, bạn chỉ cần tắt nó đi (`SetActive(false)`) và đưa lại vào hồ để chờ lần tái sử dụng tiếp theo.
    

### Cách dùng trong Unity hiện đại (Unity 2021 trở lên)

Unity đã tích hợp sẵn lớp `**ObjectPool<T>**` trong namespace `UnityEngine.Pool`, giúp bạn không cần phải tự viết lại logic hàng đợi từ đầu:

```
using UnityEngine;
using UnityEngine.Pool;

public class BulletSpawner : MonoBehaviour
{
    public GameObject bulletPrefab;
    private ObjectPool<GameObject> bulletPool;

    void Awake()
    {
        bulletPool = new ObjectPool<GameObject>(
            createFunc: () => Instantiate(bulletPrefab),       // Cách tạo mới khi hồ trống
            actionOnGet: obj => obj.SetActive(true),           // Khi lấy ra dùng
            actionOnRelease: obj => obj.SetActive(false),      // Khi trả về hồ
            actionOnDestroy: obj => Destroy(obj),              // Khi hồ vượt quá sức chứa tối đa
            collectionCheck: false,
            defaultCapacity: 20,                               // Số lượng ban đầu
            maxSize: 100                                       // Số lượng tối đa trong hồ
        );
    }

    public void Shoot()
    {
        GameObject bullet = bulletPool.Get();
        // Đặt vị trí, hướng bắn cho viên đạn...
    }

    public void ReturnBullet(GameObject bullet)
    {
        bulletPool.Release(bullet);
    }
}
```

### Lưu ý quan trọng khi sử dụng

- **Reset trạng thái:** Vì đối tượng được tái sử dụng, bạn phải nhớ reset lại các thông số của nó (vận tốc `Rigidbody`, máu, thời gian tồn tại, trạng thái animation...) mỗi khi lấy ra hoặc trả về. Nếu không, viên đạn mới lấy ra có thể vẫn giữ vận tốc cũ của lần bắn trước.
    
- **Không phải lúc nào cũng cần:** Nếu một đối tượng chỉ xuất hiện vài lần trong cả màn chơi (như Boss hoặc một cutscene), việc tạo Pool là không cần thiết và chỉ làm tốn thêm RAM giữ đối tượng đó sẵn trong bộ nhớ.
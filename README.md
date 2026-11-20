# RC-000005-RIS-M₀ — Phân loại hữu hạn kiểu của một họ IFS affine phẳng

Hình thức hóa bài báo của Dr.rer.nat Duymt và F-Group ngày 15/11/2026, trên họ bốn ánh xạ với `β = -α/3`. Mã nguồn nằm trong `FiniteType.lean`, namespace `SlidingIFS`.

## Định lý chính

```lean
theorem finite_type_iff_rational (a : ℝ) :
    (Neighbors a (attractor a)).Finite ↔ ∃ q : ℚ, a = q
```

`Neighbors` gồm các hàm tương đối `fᵤ⁻¹ ∘ fᵥ` với hai từ cùng độ dài dương và có giao thực sự. `overlap_iff` đối chiếu điều kiện giao của hai mảnh với điều kiện giao của attractor và ảnh của nó qua hàm tương đối. `attractor` được chọn từ định lý tồn tại và duy nhất của tập compact khác rỗng bất biến.

| Vị trí trong bài báo | Kết quả Lean |
|---|---|
| Định lý 1.1 | `finite_type_iff_rational`, `irrational_attractor_neighbors` |
| Bổ đề 2.1 | `f` là tương đương khả nghịch, `linear_square`, `euclidean_lip`, `euclidean_ratio_sharp`, `attractor_exists_unique` |
| Nhận xét 2.2 | `conjugate_formula`, `conjugate_euclidean_similarity`, `conjugation_preserves_finite_type` |
| Bổ đề 3.1 | `vertical_projection`, `top_fiber`, `bottom_fiber` |
| Bổ đề 4.1 và Định lý 4.2 | `equal_length_relative_affine`, `grid_words`, `rational_neighbors`, `attractor_neighbor_count` |
| Nhận xét 4.3 | `explicit_radius` |
| Bổ đề 5.1 | `translations23_exact`, `translation_realized` |
| Bổ đề 5.3 | `segment_overlap`, `segment_length`, `reflection_steps` |
| Định lý 5.4 | `initial_step`, `next_invariant`, `orbit_formula`, `orbit_injective`, `irrational_attractor_neighbors` |
| Hệ quả và ví dụ ở Mục 6 | `infinitely_many_segment_neighbors`, `zero_parameter_triangle`, `zero_parameter_finite`, `irrational_example`, `irrational_example_first_three` |

Mã dựng toán tử Hutchinson trên không gian Hausdorff của các tập compact khác rỗng, rồi áp dụng định lý điểm bất động Banach của mathlib. Sau phép đổi tọa độ `shear`, bốn ánh xạ co với hệ số (1/2). Với hệ gốc, `euclidean_lip` và `euclidean_ratio_sharp` chứng minh trực tiếp hệ số Euclid tối ưu, dùng một phân tích thành bình phương và một véc-tơ đạt dấu bằng.

Nhánh hữu tỉ dùng lưới mẫu số `D = 6q` và kiểm tra chặn đúng dạng (2(2\lfloor 2DR\rfloor+1)^2). Nhánh vô tỉ dựng dãy đơn ánh `c : ℕ → ℝ` trong `(0,2)`. Với mỗi chỉ số, mã chứng minh phép đối xứng tương ứng được thực hiện bởi hai từ cùng mức và giao chứa đoạn đáy con có độ dài dương.

## Chạy lại

Dùng Elan và Lean 4.19.0. `lake-manifest.json` cố định mathlib tại commit `c44e0c8ee63ca166450922a373c7409c5d26b00b` và cố định các phụ thuộc chuyển tiếp. Trong thư mục vừa giải nén, chạy:

```sh
lake exe cache get $(awk '/^import Mathlib\./ { gsub(/\./, "/", $2); print $2 ".lean" }' FiniteType.lean)
lake build
lake env lean -E warning FiniteType.lean
```

Lệnh cuối kiểm tra trực tiếp tệp và coi cảnh báo là lỗi. Các lệnh `#print axioms` cuối tệp in danh sách tiên đề của định lý chính, chặn số lượng và các kết quả vô hạn. Xem `verification.txt` để đối chiếu lần chạy đi kèm.

Phạm vi kiểm tra là các mệnh đề toán học đã ghi trong bảng. Các câu hỏi về điều kiện tập mở (OSC), tính disk-like, chiều Hausdorff hoặc lát phủ toàn mặt phẳng nằm ngoài kết luận phân loại hữu hạn kiểu.

## Câu hỏi mở

Với họ tham số này, những giá trị nào thỏa điều kiện tập mở (OSC)? Khi nào attractor đồng phôi với đĩa đóng? Xem `info.yaml` để biết phạm vi của kết quả đã kiểm chứng.

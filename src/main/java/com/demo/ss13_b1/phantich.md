1. thiếu hibernate.dialect khiến Hibernate không thể khởi động vì:
   - Nếu không có, Hibernate không thể giao tiếp với cơ sở dữ liệu, dẫn đến lỗi khởi động.
2. thuộc tính hibernate.hbm2ddl.auto giúp Hibernate tự động tạo bảng (medicines, prescriptions) từ Java Class
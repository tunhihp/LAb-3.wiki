Welcome to the LAb-3 wiki!
public class Lab3 {
	public class Hinhvuong{
		private String tenHinh;
		public String getTenhinh(){
			return tenHinh;
		}
		private int canh;
		public Hinhvuong(String tenHinh, int canh){
			this.tenHinh=tenHinh;
			this.canh=canh;
		}
		public float tinhchuvi(){
			return (float) (this.canh*4);
		}
		public float tinhdientich(){
			return (float) (this.canh * this.canh);
		}
	}

	public class Hinhtron{
	private String tenHinh;
	public String getTenhinh(){
		return tenHinh;
	}
	private double bankinh;
	private double duongkinh;
	public double getDuongkinh(){
		return duongkinh;
	}
	public Hinhtron(String tenHinh,double bankinh,double duongkinh){
		this.tenHinh =tenHinh;
		this.bankinh =bankinh;
		this.duongkinh =duongkinh;
	}
	public float tinhchuvi(){
		double PI=3.14;
		return (float) (this.bankinh * PI * 2);
	}
	public double tinhdientich(){
		double PI=3.14;
		return this.bankinh * this.bankinh * PI;
	}
} //bai1
public class bai2lab3 {
    public bai2lab3(){       
    }
    public  class vector{
        private double x;
        private double y;
        private double z;   
     
    public vector(double x, double y, double z ){
        this.x = x;
        this.y = y;
        this.z = z;       
    }   
    public double getx(){
        return x;      
    }
    public double gety(){
        return y; 
    }
    public double getz(){
        return z; 
}
public vector cong(vector v) {
    return new vector(x + v.getx(), y + v.gety(), z + v.getz());
}
public vector tru(vector v) {
    return new vector(x - v.getx(), y - v.gety(), z - v.getz());
}
public vector nhan(double k) {
    return new vector(k * x, k * y, k * z);
}
public double nhanVH(vector v) {
    return x * v.getx() + y * v.gety() + z * v.getz();
}
    }
} //bai2
package sinhvien;

/**
 *
 * @author Admin
 */
public class SinhVien {

    private String hoTen;
    private double diem;
    public void setHoTen(){
        return this.hoTen;
    }
    public void setDiem(double diem) {
        if(diem <0 || > 10) {
            System.out.println("Diem khong hop le");
        }
        else {
            this.diem = diem;
        }
    }
    public String getDiem() {
        return this.diem;
    }
}

public class MyClass {
    public static void main(String[] args) {
        SinhVien sv = new.SinhVien();
        sv.setHoTen("Nguyen Van Teo");
        sv.setDiem(20);
    }
} //bai3

The inspiration for this project is an amazing explanation of Fourier series by [3blue1brown](https://www.youtube.com/watch?v=r6sGWTCMz2k)

After going through the video I felt that the Fourier series is an example of Monoid .That is a  **"Hey, that is an accumulate"** moment for me . Naturally I hunt for ingredients(concepts) required to make it work with accumulate.

After going through the [3blue1brown](https://www.youtube.com/watch?v=r6sGWTCMz2k) video, you will get fair idea about the Fourier series and, importantly, how summing up number of exponentials terms with different frequencies will result in approximation of a function. 

The key take away  from the video is the Linear Algebraic notion of the series sum. That helped in finalising the fundamental type required , that is a 2D vector or a 2D Point. Adding vector addition and multiplication operations are  sufficient to make it work with std::accumulate.  
`template<typename T>
struct PointF
{
   T mx;
   T my;

   PointF(double x,double y):mx(x),my(y){}
   T x()const {return mx;}
   T y()const {return my;}
   friend PointF operator * (double v, const PointF& pt){
       return PointF{pt.mx * v,pt.my *v};
   }
   friend PointF operator + (const PointF& pt1, const PointF& pt2){
       return PointF{pt1.mx+pt2.mx,pt1.my+pt2.my};
   }
   template<typename STreamer>
   friend STreamer& operator << (STreamer& os,const PointF& pt)
   {
       os<<"PointF{" << pt.mx<<"," <<pt.my<<"}";
       return os;
   }
};`
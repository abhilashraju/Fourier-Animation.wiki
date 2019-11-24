The inspiration for this project is an amazing explanation of Fourier series by [3blue1brown](https://www.youtube.com/watch?v=r6sGWTCMz2k)

After going through the video I felt that the Fourier series is an example of Monoid .That is a  **"Hey, that is an accumulate"** moment for me . Naturally I searched for ingredients(concepts) required to make it work with accumulate.

After going through the [3blue1brown](https://www.youtube.com/watch?v=r6sGWTCMz2k) video, you will get fair idea about the Fourier series and, importantly, how summing up number of exponentials terms with different frequencies will result in approximation of a function. 

The key take away  from the video is the Linear Algebraic notion of the series sum. Which helped in finalising the fundamental type as a 2D vector. Vector addition and multiplication operations are  sufficient to make it work with std::accumulate.  

But in reality Fourier terms are exponentials to the base e and its coefficients are complex numbers. Although the 2D vector type is sufficient for summing up the series value , we need to convert the expressions consisting of exponentials and complex numbers in to 2D vector before accumulate can compute it. So we need a higher level type which can be used in the Fourier series expression. 
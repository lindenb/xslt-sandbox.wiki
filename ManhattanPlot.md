# Motivation

On friday, I saw My colleague  [@_b_l_k_](http://twitter.com/_b_l_k_) starting writing [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) XML code to draw a [Manhattan plot](https://en.wikipedia.org/wiki/Manhattan_plot). I told him that a better idea would be to  describe the data using XML and to transform the __XML__ to __SVG__ using __XSLT__. 

So, let's do this. I put the XSLT stylesheet on github at https://github.com/lindenb/xslt-sandbox/blob/master/stylesheets/bio/manhattan.xsl . And the model of data would look like this (I took the data from  [@genetics_blog](http://twitter.com/genetics_blog)'s http://www.gettinggeneticsdone.com/2011/04/annotated-manhattan-plots-and-qq-plots.html .

```xml
<?xml version="1.0"?>
<manhattan>
  <chromosome name="1" length="1500">
    <data rs="1" position="1" p="0.914806043496355"/>
    <data rs="2" position="2" p="0.937075413297862"/>
    <data rs="3" position="3" p="0.286139534786344"/>
    <data rs="4" position="4" p="0.830447626067325"/>
    <data rs="5" position="5" p="0.641745518893003"/>
 (...)
  </chromosome>
  <chromosome name="22" length="535">
    <data rs="15936" position="1" p="0.367785102687776"/>
    <data rs="15937" position="2" p="0.628192085539922"/>
(...)
    <data rs="1" position="1" p="0.914806043496355"/>
  </chromosome>
</manhattan>
```

# Result:

```
$ xsltproc manhattan.xsl model.xml > plot.svg
```

![Plot](http://i.imgur.com/HrGjouY.jpg)

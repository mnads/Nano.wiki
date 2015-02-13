<a href="http://nbviewer.ipython.org/github/mnads/Nano/blob/master/project1/Project%201.ipynb" target="_blank">Click here to view the Python Notebook in nbviewer</a>

Analyzing the NYC Subway Dataset-Michal Nadolny


<DIV ID="contents" DIR="LTR">
	<H1 CLASS="western"><A NAME="h.kc20dgddybm6"></A><FONT FACE="Liberation Sans Narrow, sans-serif">Overview</FONT></H1>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>In this
	project, you look at the NYC Subway data and figure out if more
	people ride the subway when it is raining versus when it is not
	raining. </B></FONT>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>This project
	consists of two parts. In Part 1 of the project, you should have
	completed the questions in Problem Sets 2, 3, 4, and 5 in the
	Introduction to Data Science course. This document addresses part 2
	of the project. Please use this document as a template and answer
	the following questions to explain your reasoning and conclusion
	behind your work in the problem sets. You will attach a document
	with your answers to these questions as part of your final project
	submission.</B></FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">I
	have reworked a lot of code from my original submission which led me
	to better analysis based on my evaluation. My references are listed
	at the bottom of this document.</FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">To
	start the project I first took a look at some sample data so I can
	understand the data structure through reading the csv into a
	dataframe, then using .head() to take a peek at the structure of the
	data as well as explored the weather variables in the pdf. </FONT>
	</P>
	<H1 CLASS="western"><A NAME="h.dknrkp3j7jd4"></A><FONT FACE="Liberation Sans Narrow, sans-serif">Section
	1. Statistical Test</FONT></H1>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>1.1 Which
	statistical test did you use to analyze the NYC subway data? Did you
	use a one-tail or a two-tail P value? What is the null hypothesis?
	What is your p-critical value?</B></FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">I
	ran the Mann-Whitney U two-tail test which tests if two populations
	are the same. In this case the null hypothesis (H0) was: The count
	of turnstile entries during rain days and non rain days IS the same
	and NOT significantly different. My p-critical value was .05 </FONT>
	</P>
	<P><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>1.2 Why is
	this statistical test applicable to the dataset? In particular,
	consider the assumptions that the test is making about the
	distribution of ridership in the two samples. </B></FONT>
	</P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">The
	Mann-Whitney U two tail test is applicable to the data set because
	the test does not assume the data is drawn from any particular
	probability distribution.  There is also are a large set of values
	and the data is non-normal making this non-parametric test
	applicable.</FONT></P>
	<P><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>1.3 What
	results did you get from this statistical test? These should include
	the following numerical values: p-values, as well as the means for
	each of the two samples under test. </B></FONT>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif">MannWhitneyU test
	U= 153635120.5 , p= nan </FONT>
	</P>
	<P>Needed to calculate p manually because it is not calculating
	correctly</P>
	<P>P value= 2.74134693571e-06 = 0.000002</P>
	<P>P times two because two tailed= 5.48269387142e-06 = 0.000005</P>
	<P>No Rain Entries Mean: 1845.53943866</P>
	<P>Rain Entries Mean: 2028.19603547</P>
	<P><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>1.4 What is
	the significance and interpretation of these results?</B></FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">Since
	the resulted p-value 0.000005&lt;0.05 this means the null hypothesis
	is rejected.  This indicates the number of entries during rain days
	and non rain days is NOT the same and IS significantly different.</FONT></P>
	<H1 CLASS="western"><A NAME="h.z24p4e3rt9ik"></A><FONT FACE="Liberation Sans Narrow, sans-serif">Section
	2. Linear Regression</FONT></H1>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>2.1 What
	approach did you use to compute the coefficients theta and produce
	prediction for ENTRIESn_hourly in your regression model:</B></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Gradient
		descent (as implemented in exercise 3.5)</B></FONT></P>
		<LI><P STYLE="margin-bottom: 0in"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>OLS
		using Statsmodels </B></FONT>
		</P>
		<LI><P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Or
		something different?</B></FONT></P>
	</OL>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">To
	compute the coefficients theta and produce prediction for
	ENTRIESn_hourly in regression model I applied OLS using Statsmodels.
	</FONT>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>2.2 What
	features (input variables) did you use in your model? Did you use
	any dummy variables as part of your features?</B></FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">I
	used rain, hour, tempi, pressurei, and EXITSn_hourly as input
	variables.</FONT></P>
	<PRE CLASS="western"></PRE><P>
	<FONT FACE="Liberation Sans Narrow, sans-serif"><B>2.3 Why did you
	select these features in your model? We are looking for specific
	reasons that lead you to believe that the selected features will
	contribute to the predictive power of your model. </B></FONT>
	</P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">Here
	are the reasons for each:</FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Rain</B>
	and <B>hour</B> were the main features needed to compare ridership.</FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Tempi</B>
	because my intuition told me temperature would be a factor in how
	many people ride.</FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Pressurei</B>
	was also based on intuition because I know may people that are
	affected with strong headaches when the pressure changes, makes them
	want to call out of work.</FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>EXITSn_hourly</B><SPAN STYLE="font-weight: normal">
	was used as it drastically improved my R2 value from 0.349 to 0.593.
	However it also added the warning of there might be an indication
	that there are strong multicollinearity or other numerical problems
	in my summary.</SPAN></FONT></P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>2.4 What are
	the coefficients (or weights) of the non-dummy features in your
	linear regression model?</B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><FONT SIZE=3>rain=83.099799</FONT></FONT></P>
	<P>hour=56.682793</P>
	<P>tempi=0.496865</P>
	<P>pressurei=5.047889</P>
	<P>EXITSn_hourly=0.819525</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>2.5 What is
	your model’s R2 (coefficients of determination) value?</B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><SPAN STYLE="font-weight: normal">My
	R2 value came out to be</SPAN></FONT> 0.593</P>
	<P><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>2.6 What does
	this R2 value mean for the goodness of fit for your regression
	model? Do you think this linear model to predict ridership is
	appropriate for this dataset, given this R2 value?</B></FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">The
	closer the R2 value it is to 1, the better the model is.  Yes I
	think it is appropriate for this dataset as R2 is it closer to 1
	than it is to 0. Here are more details to my OLS regression results:</FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">print
	prediction.summary()</FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">print
	prediction.params</FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">print
	prediction.predict()</FONT></P>
	<PRE CLASS="western">OLS Regression Results                            
==============================================================================
Dep. Variable:        ENTRIESn_hourly   R-squared:                       0.593
Model:                            OLS   Adj. R-squared:                  0.593
Method:                 Least Squares   F-statistic:                 1.242e+04
Date:                Sun, 08 Feb 2015   Prob (F-statistic):               0.00
Time:                        14:54:10   Log-Likelihood:            -3.8943e+05
No. Observations:               42649   AIC:                         7.789e+05
Df Residuals:                   42644   BIC:                         7.789e+05
Df Model:                           5                                         
=================================================================================
                    coef    std err          t      P&gt;|t|      [95.0% Conf. Int.]
---------------------------------------------------------------------------------
rain             83.0998     26.857      3.094      0.002        30.460   135.740
hour             56.6828      1.674     33.860      0.000        53.402    59.964
tempi             0.4969      1.377      0.361      0.718        -2.202     3.195
pressurei         5.0479      2.872      1.758      0.079        -0.581    10.676
EXITSn_hourly     0.8195      0.005    159.841      0.000         0.809     0.830
==============================================================================
Omnibus:                    30026.619   Durbin-Watson:                   1.292
Prob(Omnibus):                  0.000   Jarque-Bera (JB):          1548963.926
Skew:                           2.823   Prob(JB):                         0.00
Kurtosis:                      31.979   Cond. No.                     6.39e+03
==============================================================================

Warnings:
[1] The condition number is large, 6.39e+03. This might indicate that there are
strong multicollinearity or other numerical problems.
rain             83.099799
hour             56.682793
tempi             0.496865
pressurei         5.047889
EXITSn_hourly     0.819525
dtype: float64
[  180.32193989   405.26677701   863.89889568 ...,   872.88581053
  1097.47808785  1320.33450774]</PRE><H1 CLASS="western">
	<A NAME="h.2c7kte8vcpcr"></A><FONT FACE="Liberation Sans Narrow, sans-serif">Section
	3. Visualization</FONT></H1>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Please include
	two visualizations that show the relationships between two or more
	variables in the NYC subway data. You should feel free to implement
	something that we discussed in class (e.g., scatter plots, line
	plots, or histograms) or attempt to implement something more
	advanced if you'd like. </B></FONT>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Remember to
	add appropriate titles and axes labels to your plots. Also, please
	add a short description below each figure commenting on the key
	insights depicted in the figure. </B></FONT>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>3.1 One
	visualization should contain two histograms: one of &nbsp;ENTRIESn_hourly
	for rainy days and one of ENTRIESn_hourly for non-rainy days. </B></FONT>
	</P>
	<UL>
		<LI><P STYLE="margin-bottom: 0in"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>You
		can combine the two histograms in a single plot or you can use two
		separate plots. </B></FONT>
		</P>
		<LI><P STYLE="margin-bottom: 0in"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>If
		you decide to use to two separate plots for the two histograms,
		please ensure that the x-axis limits for both of the plots are
		identical. It is much easier to compare the two in that case. </B></FONT>
		</P>
		<LI><P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>For the
		histograms, you should have intervals representing the volume of
		ridership (value of ENTRIESn_hourly) on the x-axis and the
		frequency of occurrence on the y-axis. For example, each interval
		(along the x-axis), the height of the bar for this interval will
		represent the number of records (rows in our data) that have
		ENTRIESn_hourly that falls in this interval.</B></FONT></P>
	</UL>
	<UL>
		<LI><P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Remember
		to increase the number of bins in the histogram (by having larger
		number of bars). The default bin width is not sufficient to capture
		the variability in the two samples. </B></FONT>
		</P>
	</UL>
	<P STYLE="font-weight: normal"><IMG SRC="P1ShortQuestions_html_m18a79ca5.png" NAME="graphics5" ALIGN=LEFT WIDTH=594 HEIGHT=458 BORDER=0><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">Here
	is an overall view of the Data. From this visualization we can see
	that the data is not normally distributed so we cannot run Welch's t
	test. The chart also shows there are a lot more rows of no rain days
	than rain days.</FONT></P>
	<P><BR><BR>
	</P>
	<P><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>3.2 One
	visualization can be more freeform. Some suggestions are:</B></FONT></P>
	<UL>
		<LI><P STYLE="margin-bottom: 0in"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Ridership
		by time-of-day or day-of-week </B></FONT>
		</P>
		<LI><P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Which
		stations have more exits or entries at different times of day</B></FONT></P>
	</UL>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">Here
	is another view more detailed view of how many people are entering
	on rainy and non rainy days for each of the sampled hours. We can
	observe at 4am there is a high frequency of data rows with small
	amounts of entries, most on non rainy days.</FONT></P>
	<P STYLE="font-weight: normal"><IMG SRC="P1ShortQuestions_html_3a1d661e.png" NAME="graphics3" ALIGN=LEFT WIDTH=665 HEIGHT=467 BORDER=0><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">Here
	are some other interesting visualizations of data which shows the
	total volumes per hour on Entries and Exits. Here we can observe the
	highest cumulative ridership at the 20th hour, mostly with no rain.
	It also shows Entries and Exit volumes are distributed in similar
	hour patterns.</FONT></P>
	<P><IMG SRC="P1ShortQuestions_html_2d6c2a06.png" NAME="graphics1" ALIGN=LEFT WIDTH=653 HEIGHT=410 BORDER=0><IMG SRC="P1ShortQuestions_html_m41803138.png" NAME="graphics2" ALIGN=LEFT WIDTH=599 HEIGHT=380 BORDER=0><BR><BR>
	</P>
	<H1 CLASS="western"><FONT FACE="Liberation Sans Narrow, sans-serif">Section
	4. Conclusion</FONT></H1>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Please address
	the following questions in detail. Your answers should be 1-2
	paragraphs long.</B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>4.1 From your
	analysis and interpretation of the data, do more people ride the NYC
	subway when it is raining or when it is not raining? </B></FONT>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><SPAN STYLE="font-weight: normal">From
	my analysis and interpretation of the subway turnstiles data it is
	inconclusive if more more people ride the NYC subway when it is
	raining or when it is not raining. The Mann-Whitney U two tail test
	concluded that there was a significant difference between ridership.
	Further analysis needs to take place to confirm and check other
	possibilities of why this data is the way it is. </SPAN>There are
	many more data points with non rainy days than with rainy days, and
	so the histograms look much larger, but this doesn't show us the
	average ridership. </FONT>
	</P>
	<P><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>4.2 What
	analyses lead you to this conclusion? You should use results from
	both your statistical tests and your linear regression to support
	your analysis.</B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><SPAN STYLE="font-weight: normal">A
	combination of Mann-Whitney U test, OLS stats, and the histogram
	helped me to make my conclusion. Visualizing the data with the use
	of colors to analyze rain was a good indicator of rain vs no rain
	across the entire data set. While </SPAN><FONT FACE="Liberation Sans Narrow, sans-serif"><SPAN STYLE="font-weight: normal">No
	Rain Entries Mean was 1845.53943866 and Rain Entries Mean was
	2028.19603547, the count of rows was 33,064 to 9,585 respectively.
	These numbers show more evidence that the data is inconclusive
	because there are more values of No Rain days.</SPAN></FONT></FONT></P>
	<H1 CLASS="western"><A NAME="h.pn29jy1lzw03"></A><FONT FACE="Liberation Sans Narrow, sans-serif"><BR>Section
	5. Reflection</FONT></H1>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif">Please address
	the following questions in detail. Your answers should be 1-2
	paragraphs long.</FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>5.1 Please
	discuss potential shortcomings of the methods of your analysis,
	including:</B></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Dataset,</B></FONT></P>
		<LI><P STYLE="margin-bottom: 0in"><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Linear
		regression model,</B></FONT></P>
		<LI><P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>Statistical
		test.</B></FONT></P>
	</OL>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><SPAN STYLE="font-weight: normal">In
	my analysis of the dataset I found that the precipi with it's
	relationship to time and station variables might have made more
	sense to analyze than the rain variable because it showed the exact
	precipitation inches, while the rain variable only indicated 1 if it
	rained at any point in the day. The data rows accounted for 5
	different time intervals throughout the day. Ridership can vary
	based on if it is raining at the time in the day, not just that day
	overall. Some other variables that could have effect ridership could
	be events s</SPAN>uch as basketball, baseball games, and/or power
	outages due to rain.</FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif">For the linear
	regression model(<SPAN STYLE="font-weight: normal">OLS using
	Statsmodels)</SPAN><B> </B><SPAN STYLE="font-weight: normal">I could
	not get the R2 value higher than .40 without using the EXITSn_hourly
	field, which might be causing multicollinearity. It drastically
	improved my R2 value from 0.349 to 0.593. As for the statistical
	test MannWhitneyU two tailed, the code
	U,p=scipy.stats.mannwhitneyu(rain,norain) gave me a nan p value.
	Seemed however if I ran the same one line code on the Original Data
	set file, it did calculate correctly. The workaround was to
	calculate the new p value using the more lengthy code. </SPAN></FONT>
	</P>
	<P STYLE="font-weight: normal"><BR><BR>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>5.2 (Optional)
	Do you have any other insight about the dataset that you would like
	to share with us?</B></FONT></P>
	<P STYLE="font-weight: normal"><FONT FACE="Liberation Sans Narrow, sans-serif">While
	sticking with my conclusion that more testing needed to be done, my
	brain stumbled upon another way to analyze the dataset. You can see
	it in my notebook right under the Overall Entries Hourly vs
	Frequency chart. This chart made me see that most of the no rains
	were with small amounts of Entries Hourly. This made me think to
	filter out(ignore) any row less than 2,500 Entries Hourly from both
	rain and non rain day. From there, I took a random sample of 2,000
	rows from rain and no rain data and analyzed the means. I ran the
	test 2,000 times and everytime the mean was higher on rain days.
	This leads me to believe that ridership during rainy days is higher,
	but this is just an assumption and might not take more variables
	into consideration.</FONT></P>
	<P><BR><BR>
	</P>
	<H1 CLASS="western"><FONT FACE="Liberation Sans Narrow, sans-serif">References</FONT></H1>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://piazza.com/">http://piazza.com</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://blog.yhathq.com/posts/ggplot-for-python.html">http://blog.yhathq.com/posts/ggplot-for-python.html</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="https://github.com/upjohnc/udacity">https://github.com/upjohnc/udacity</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="https://github.com/remondo/Udacity-DS101-IntroToDataScience">https://github.com/remondo/Udacity-DS101-IntroToDataScience</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://stats.stackexchange.com/questions/116315/problem-with-mann-whitney-u-test-in-scipy">http://stats.stackexchange.com/questions/116315/problem-with-mann-whitney-u-test-in-scipy</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://docs.scipy.org/doc/numpy/reference/generated/numpy.mean.html">http://docs.scipy.org/doc/numpy/reference/generated/numpy.mean.html</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://docs.scipy.org/doc/numpy/reference/generated/numpy.sum.html">http://docs.scipy.org/doc/numpy/reference/generated/numpy.sum.html</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://statsmodels.sourceforge.net/devel/generated/statsmodels.regression.linear_model.OLS.html">http://statsmodels.sourceforge.net/devel/generated/statsmodels.regression.linear_model.OLS.html</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://en.wikipedia.org/wiki/Ordinary_least_squares">http://en.wikipedia.org/wiki/Ordinary_least_squares</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://en.wikipedia.org/w/index.php?title=Linear_least_squares_(mathematics">http://en.wikipedia.org/w/index.php?title=Linear_least_squares_(mathematics</A>)</B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B><A HREF="http://en.wikipedia.org/wiki/Polynomial_regression">http://en.wikipedia.org/wiki/Polynomial_regression</A></B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>http://blog.minitab.com/blog/adventures-in-statistics/how-high-should-r-squared-be-in-regres
	</B></FONT>
	</P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>sion-analysis</B></FONT></P>
	<P><FONT FACE="Liberation Sans Narrow, sans-serif"><B>http://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.describe.html</B></FONT></P>
	<P><BR><BR>
	</P>
	<P><BR><BR>
	</P>
	<P><BR><BR>
	</P>
	<P><BR><BR>
	</P>
	<P><BR><BR>
	</P>
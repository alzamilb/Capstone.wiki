
# Xilun Guo
## Progress since last week:
We met with our client this Monday for showing our current status of the project. Specifically, we talked about the result data from PSPNet, and he was satisfied with them. We also told him which object in which result can't be recognized(The color of the object is not correct or can't be found). Also, we found a possibility that the unexpected results from FCN might be able to be solved by using colormap from Matlab due to most objects in the images are black and they might be just not mapped some colors correctly(meaning that it is not the fault from FCN with cityscape model). 
We merged all video data into four big videos with normal, rainy, sunny, and snowy cases in the Steed server. Also, we made them as image data by the end of this week. Those works took us a long time to finish during this week.

## Any problems you encountered:
Since we have a lot of data to modify, it took us some time to figure out a way to do so. We finally merge them in Steed server, which is accelerated by GPU, so it doesn't take even one minute to modify 200 GB data. However, we did have hard time to upload and download from the server.
We are working on the RefineNet algorithm, but I can't find enough guideline from the designers' Github site. The worse thing is that I got so many errors while testing the default images. I have to do a lot of research to fix all of them since I am not familiar with Matlab. I like the process and enjoy to learn in the process, though. 

## Plan for next week:
We planned to set up a program to have Steed server to run PSPNet as well as RefineNet to test through all data we have. After we got all results, and we will start to do analysis among them with either the tool from Github or manually comparing using matrix for now.

# Tanner Fry
## Progress since last week:
Met with Dr. Li and updated him on our progress. Also showed him the image processing we have done. He Seemed happy with our progress but asked us to have everything done and tested by the end of the term. Started pulling frames out of  our entire dataset after a lot of work getting things put together.

## Any problems you encountered:
Nope

## Plan for next week:
Finish pulling out images and work on testing our algorithms. 


# Basil Alzamil
## Progress since last week:
We met with Dr. Li, and we set up a meeting on Monday of Spring Break. He also advised me on how to over come the obstacle that I've been facing with the dilation algorithm.

## Any problems you encountered:
I am still struggling with having dilation algorithm running. At this point, I'm reaching out for help from either Kevin or form Jialin.

## Plan for next week:
My group and I are meeting this weekend to work on the Final Progress Report. Also, I will have the 3rd algorithm this weekend, or by the beginning of next week the latest.
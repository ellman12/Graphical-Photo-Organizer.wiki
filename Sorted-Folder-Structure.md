When an item is sorted, it can end up in two places. If it had a Date Taken, its sorted path would follow this format:<br>
`destDirRootPath/yyyy/M MMMM/d/filename.jpg`

Where...<br>
`destDirRootPath` is the root path where sorted items go.<br>
`yyyy` is the Date Taken year.<br>
`M` is the number of the month without a leading 0. I.e., 1-12.<br>
`MMMM` is the full name of the month, like 'January'.<br>
`d` is the day of the month without a leading 0. I.e., 1-31.<br>

If an item doesn't have a Date Taken, it gets sent to the `Unknown Date Taken` folder, which is located alongside the year folders. There are no other folders inside the `Unknown Date Taken` folder, just the files.<br>
![image](https://user-images.githubusercontent.com/56001219/173249817-dd167f7b-56c2-4ece-a26e-058fc0b88c90.png)

An example of where files could get sent when sorted.<br>
![image](https://user-images.githubusercontent.com/56001219/173249826-015c14df-62b9-442c-b9f4-a5935455438f.png)
![image](https://user-images.githubusercontent.com/56001219/173249835-1f3d3151-40c0-4bf0-b64b-d60a62a0dc8d.png)
![image](https://user-images.githubusercontent.com/56001219/173249843-be9d69a5-55fd-4ac6-a4e6-3310069bc411.png)
```
  for (int index = 0; index < eyeData.length - 1; index++) {
    int nextIndex = index + 1; 
    while (eyeData[index][0] == eyeData[nextIndex][0] && eyeData[index][1] == eyeData[nextIndex][1] && nextIndex < eyeData.length - 1) {
      nextIndex++;
    }
    float diffX = eyeData[nextIndex][0] - eyeData[index][0];
    float diffY = eyeData[nextIndex][1] - eyeData[index][1];
    for (int i = index + 1; i < nextIndex; i++) {
      // nextIndex - index - 1で個数になる気がする
      eyeData[i][0] = eyeData[index][0] + diffX / (nextIndex - index - 1);
      eyeData[i][1] = eyeData[index][1] + diffY / (nextIndex - index - 1);
    }
  }
```

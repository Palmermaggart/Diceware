String[] list = new String[66667];
ArrayList<String> madeWords = new ArrayList<String>();

void setup() {
  size(1000, 800);
  textSize(40);
  textAlign(CENTER, CENTER);
  String[] lines = loadStrings("eff_large_wordlist.txt");
  for (int i = 0; i < lines.length; i++) {
    String[] bits = split(lines[i], '\t');
    int num = int(bits[0]);
    if (num < list.length) {
      list[num] = bits[1];
    }
  }
}

void draw() {
  background(235);

  fill(50);
  textSize(22);
  text("press SPACE to add a word", width/2, 60);
  float yStart = height/2 - (madeWords.size() * 45) / 2;

  textSize(45);
  for (int i = 0; i < madeWords.size(); i++) {
    String w = madeWords.get(i);
    text(w, width/2, yStart + i * 55);
  }
}

void keyPressed() {
  if (key == ' ') {
    // roll 5 dice
    String dice = "";
    for (int i = 0; i < 5; i++) {
      int r = int(random(1, 7)); // 1 to 6
      dice += r;
    }

  
  }
}

## Основи на IDE Visual Studio 2010/Visual C# 2010 Express Edition

### Visual C# 2010 Express Edition

![Visual C# 2010 Express Edition](http://i.imgur.com/KsFfE4b.png)

[Download link](http://www.microsoft.com/visualstudio/en-us/products/2010-editions/visual-csharp-express)

### Креирање едноставна конзолна апликација

![Imgur](http://i.imgur.com/KsFfE4b.png)

1. Креирајте проект конзолна апликација преку избор на 
 `File -> New Project`
2. Во VS, изберете Visual C# во прозорецот за темплејти и изберете тип на проект **Console Application**. Во VCE, едноставно изберете **Console Application**.
 - Кликнете ОК
 - Ако користите VCE, откако проектот ќе се иницијализира кликнете на копчето **Save All** на алатникот или изберете `Save All` од `File` менито
3. Откако ќе се инцијалиизра проектот, додадете ги следните линии код во датотеката прикажана на основниот прозорец:
        static void Main(string[] args)
        {
            // Output text to the screen.
            Console.WriteLine("Hello World from C#!");
            Console.ReadKey();
        }

4. Изберете `Debug -> Start Debugging`. По неколку моменти ќе го погледнете следниот прозорец.

![Imgur](http://i.imgur.com/mgUG2Rl.png)

5. Притеснете го било кое копче за да излезете од апликацијата.

### The Solution Explorer

Во Solution Explorer се прикажани сите датотеки од кои се состои еден проект.

![Imgur](http://i.imgur.com/3mDttcJ.png)

[Imgur](http://i.imgur.com/ZxQr27u.png)

### The Properties Window

Во Properties Window се прикажуваат дополнителни информации за сѐ што е селектирано.

[Imgur](http://i.imgur.com/rCAXrI3.png)

### The Error List Window

Во Error List Window се прикажуваат сите грешки (errors) и предупредувања (warnings) во проектот.

[Imgur](http://i.imgur.com/euK1ko6.png)

## Креирање едноставна Windows Forms апликација

### Windows Forms апликации

[Imgur](http://i.imgur.com/O4abmmA.png)

### Креирање Windows Forms апликација

1. Креирајте проект Windows Forms апликација преку избор на `File -> New Project`. Во VS, изберете Visual C# во прозорецот за темплејти и изберете тип на проект `Windows Forms Application`. Во VCE, едноставно изберете `Windows Forms Application`.
2. Кликнете ОК да се креира проектот. Треба да гледате празна Windows форма. Преку Toolbox со двоен клик или со влечење додадете копче (button) во главната форма на апликацијата (Form1).
3. Двоен клик на копчето кое што го дадовте во формата. Треба да се прикаже C# кодот на Form1.cs. Додадете ја следната линија код:

        private void button1_Click(object sender, EventArgs e)
        {
            MessageBox.Show("The first Windows app in the book!");
        }

4. Извршете ја апликацијата.
5. Кликнете на копчето за да се отвори дијалогот со пораката.
6. Кликнете OK и исклучете ја апликацијата со клик на X во десниот горен агол како кај сите стандардни Windows апликации.

[Imgur](http://i.imgur.com/PE4VMQP.png)

### Windows Forms code behind

[Imgur](http://i.imgur.com/PQybvsI.png)
using System.Text;

record Person(string Id, string? DisplayName, string? Email, List<string>? Roles)
{
    public string? DisplayName { get; set; } = DisplayName;
}

internal class Program
{
    static void Main(string[] args)
    {
        Console.OutputEncoding = Encoding.UTF8;

        Person a = new Person("1", "Алексей", "alex@mail.ru",
            new List<string> { "Администратор" });

        Person b = new Person("2", null, null, null);

        Console.WriteLine(Show(a));
        Console.WriteLine(Show(b));

        b.DisplayName ??= "Гость";
        Console.WriteLine(b.DisplayName);

        b.DisplayName ??= "Новое имя";
        Console.WriteLine(b.DisplayName);

        // Console.WriteLine(b.Email.Length);
    }

    static string Show(Person a)
    {
        string b = a.DisplayName ?? "Пользователь";
        string c = a.Email?.ToUpper() ?? "не указана";
        string d = a.Roles?[0] ?? "без роли";

        return $"Имя: {b}, Почта: {c}, Роль: {d}";
    }
}

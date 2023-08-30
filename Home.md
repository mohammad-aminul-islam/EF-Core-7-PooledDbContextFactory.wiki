# Results:

![Result](https://github.com/mohammad-aminul-islam/EF-Core-7-PooledDbContextFactory/assets/64531786/d3558e71-fca3-42af-a553-a239ceae8e33)

Single factory is **0.935 ms** faster and needs **0.09 MB or 92.16 KB** less memory.

### Global Setup( this code will execute just one time)
```
  public DbContextOptions<AppDBContext>? Options { get; set; }
  public PooledDbContextFactory<AppDBContext>? factory { get; set; }

  [GlobalSetup]
  public void GlobalSetup()
  {
      Options = new DbContextOptionsBuilder<AppDBContext>()
                 .UseSqlServer(@"Server=localhost;Database=SERILOG;Trusted_Connection=True;Encrypt=false")
                 .Options;
      factory = new PooledDbContextFactory<AppDBContext>(Options);
  }
```

### With single factory code. Global factory is used here.
```
 [Benchmark]
 public void Get_With_Single_Factory_Instance()
 {
     var dbcontext = factory.CreateDbContext();
     var data = dbcontext.Logs.ToList();
     dbcontext.Dispose();
 }

```

### Creating a factory every time you call this method.
```
 [Benchmark]
 public void Get_With_Multiple_Factory_Instance()
 {
     var options = new DbContextOptionsBuilder<AppDBContext>()
                 .UseSqlServer(@"Server=localhost;Database=SERILOG;Trusted_Connection=True;Encrypt=false")
                 .Options;

     var poolFactory = new PooledDbContextFactory<AppDBContext>(options);
     var dbcontext = poolFactory.CreateDbContext();
     var data = dbcontext.Logs.ToList();
     dbcontext.Dispose();
 }

```

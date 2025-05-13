#### [ Note ](#Note)
#### [ Entity ](#Entity)

##### Note
- To work with files, it is enough to declare an entity with a property of the `string`-type and `[DataType(DataType.Upload)]`-attribute. This property will be used to story a file-name in the database. 
- The first important requirement is that this property must be part of the primary key, since it is not possible to create two files with the same name in the repository (for instabce, in the same folder of the file system).
- Secondly, you cannot define the `update` method. The only `add` and `delete` methods are implemented.

#### Entity
- In the `Phbk` folder of the `rupbes.firstapp.Domain.csproj` project, create a class as shown below:

````csharp
using System;
using System.ComponentModel.DataAnnotations;
using Volo.Abp.Auditing;
using Volo.Abp.Domain.Entities;
using Volo.Abp.MultiTenancy;

namespace rupbes.firstapp.Phbk
{
    public class PhbkFile : BasicAggregateRoot, IMultiTenant, IHasConcurrencyStamp
    {
        [Display(Description = "File Id", Name = "File Id", Prompt = "Enter File Id", ShortName = "File Id")]
        [Required]
        public virtual int FileId { get; protected set; } = default!;

        [Display(Description = "File Name", Name = "File Name", Prompt = "Enter File Name", ShortName = "File Name")]
        [StringLength(72, MinimumLength = 1, ErrorMessage = "Invalid")]
        [DataType(DataType.Upload)]
        [Required]
        public virtual string FlNm { get; protected set; } = default!;

        [DisableAuditing]
        [Display(Description = "Concurrency Stamp", Name = "Concurrency Stamp", Prompt = "Enter Concurrency Stamp", ShortName = "Concurrency Stamp")]
        [StringLength(40, MinimumLength = 0, ErrorMessage = "Invalid")]
        [Required]
        [ConcurrencyCheck]
        public virtual string ConcurrencyStamp { get; set; } = default!;

        [Display(Description = "Tenant id", Name = "Tenant Id", Prompt = "Enter Tenant Id", ShortName = "Tenant Id")]
        public virtual Guid? TenantId { get; protected set; }

        public PhbkFile() : base()
        {
            ConcurrencyStamp = Guid.NewGuid().ToString("N");
        }

        public PhbkFile(int fileId, string flNm) : base()
        {
            FileId = fileId;
            FlNm = flNm;
            ConcurrencyStamp = Guid.NewGuid().ToString("N");
        }

        public override object[] GetKeys()
        {
            return new object[] { FileId, FlNm };
        }

    }
}
````
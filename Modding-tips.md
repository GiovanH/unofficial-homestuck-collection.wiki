Document useful variables and fun things to hook here.


`archive.tweaks.modHomeRowItems` allows you to add new icons to the home screen:

```js
    edit(archive) {
        archive.tweaks.modHomeRowItems.push({
            href: "assets://archive/wizardyherbert/WH.pdf",
            thumbsrc: "/archive/collection/archive_wh.png",
            date: "Jul 2008",
            title: 'Wizardy Herbert and the Mobius Slipknot',
            description: `<p class="whdesc">JUNIOR ACCOUNTING CAMP: It really <i>“adds up”</i> for your child’s future!</p>`
        })
    }
```
# err spelling
`<!-- 以下是后端传回的html样式 -->
                    <div style="background:rgb(79,145,210);width:140px;margin:20px;position:relative;top:10px" >
                        <li style="color:#fff;text-indent:5px;">单词拼写错误</li>
                    </div>
                    <div style="margin:0 10px 0 20px;font-size:18px">
                        <span style="text-decoration:line-through; color:#FF0000"><span style="color:#000">efficiant</span></span>
                        <img src="/static/img/array.png" style="width:40px;">
                        <span style="background:rgb(79,145,210);color:#fff;padding:4px;">efficient</span>
                    </div>
                    <div style="margin:10px 10px 10px 20px;">One cares about making the process repeatable and <span style="color:rgb(79,145,210);font-weight:bold">efficient</span></div>
                `
# err grammar
`<!-- 以下是后端传回的html样式 -->
                    <div style="background:rgb(79,145,210);width:140px;margin:20px;position:relative;top:10px" >
                        <li style="color:#fff;text-indent:5px;">词组搭配错误</li>
                    </div>
                    <div style="margin-left:20px;font-size:18px">
                        <span style="text-decoration:line-through; color:#FF0000"><span style="color:#000">convenient for</span></span>
                        <img src="/static/img/array.png" style="width:40px;">
                        <span style="background:rgb(79,145,210);color:#fff;padding:4px;">convenient to</span>
                    </div>
                    <div style="font-weight:bold;color:rgb(113,113,113);margin:10px 10px 0 20px;">A <span style="background:rgb(79,145,210);color:#fff">convenient</span> time <span style="background:rgb(79,145,210);color:#fff">for</span> receive guests.</div>
                    <div style="color:rgb(117,117,117);margin:0 10px 0 20px;line-height:15px;">suitable for your purpose and needs and causing xxx</div>
                    <div style="color:rgb(79,145,210);font-weight:bold;font-size:17px;margin:0 10px 0 20px;">examples</div>
                    <div style="color:rgb(117,117,117);font-style:oblique;margin:0 10px 10px 20px;line-height:15px;">
                        <span>This place is close and <span>convenient to</span> the street car</span>
                    </div>
                `
# err semantic
`<!-- 以下是后端传回的html样式 -->
                    <div style="background:rgb(79,145,210);width:140px;margin:20px;position:relative;top:10px" >
                        <li style="color:#fff;text-indent:5px;">知识性错误</li>
                    </div>
                    <div style="margin:0 10px 0 20px">整句话无语法性错误，但语义有知识性错误</div>
                    <div style="margin:0 10px 0 20px;color:rgb(117,117,117);">The <span style="color:#ff0000">Imperial Palace</span> has a long history originated in <span style="color:#ff0000;text-decoration:line-through;">Qing</span> Dynasty</div>
                    <div style="margin:0 10px 0 20px;color:rgb(79,145,210);">The Imperial Palace has a long history originated in Ming Dynasty</div>
`
# sug spelling
`<!-- 以下是后端传回的html样式 -->
                    <div style="background:rgb(79,145,210);width:140px;margin:20px;position:relative;top:10px" >
                        <li style="color:#fff;text-indent:5px;">单词拼写错误</li>
                    </div>
                    <div style="margin:0 10px 0 20px;font-size:18px">
                        <span style="text-decoration:line-through; color:rgb(238,188,80)"><span style="color:#000">efficiant</span></span>
                        <img src="/static/img/array.png" style="width:40px;">
                        <span style="background:rgb(79,145,210);color:#fff;padding:4px;">efficient</span>
                    </div>
                    <div style="margin:10px 10px 10px 20px;">One cares about making the process repeatable and <span style="color:rgb(79,145,210);font-weight:bold">efficient</span></div>
                `
# sug grammar
`<!-- 以下是后端传回的html样式 -->
                    <div style="background:rgb(79,145,210);width:140px;margin:20px;position:relative;top:10px" >
                        <li style="color:#fff;text-indent:5px;">词组搭配错误</li>
                    </div>
                    <div style="margin-left:20px;font-size:18px">
                        <span style="text-decoration:line-through; color: rgb(238,188,80);"><span style="color:#000">convenient for</span></span>
                        <img src="/static/img/array.png" style="width:40px;">
                        <span style="background:rgb(79,145,210);color:#fff;padding:4px;">convenient to</span>
                    </div>
                    <div style="font-weight:bold;color:rgb(113,113,113);margin:10px 10px 0 20px;">A <span style="background:rgb(79,145,210);color:#fff">convenient</span> time <span style="background:rgb(79,145,210);color:#fff">for</span> receive guests.</div>
                    <div style="color:rgb(117,117,117);margin:0 10px 0 20px;line-height:15px;">suitable for your purpose and needs and causing xxx</div>
                    <div style="color:rgb(79,145,210);font-weight:bold;font-size:17px;margin:0 10px 0 20px;">examples</div>
                    <div style="color:rgb(117,117,117);font-style:oblique;margin:0 10px 10px 20px;line-height:15px;">
                        <span>This place is close and <span>convenient to</span> the street car</span>
                    </div>
                `
# sug semantic
`<!-- 以下是后端传回的html样式 -->
                    <div style="background:rgb(79,145,210);width:140px;margin:20px;position:relative;top:10px" >
                        <li style="color:#fff;text-indent:5px;">知识性错误</li>
                    </div>
                    <div style="margin:0 10px 0 20px">整句话无语法性错误，但语义有知识性错误</div>
                    <div style="margin:0 10px 0 20px;color:rgb(117,117,117);">The <span style="color: rgb(238,188,80);">Imperial Palace</span> has a long history originated in <span style="color:rgb(238,188,80);text-decoration:line-through;">Qing</span> Dynasty</div>
                    <div style="margin:0 10px 0 20px;color:rgb(79,145,210);">The Imperial Palace has a long history originated in Ming Dynasty</div>
`
# sug structure
`<!-- 以下是后端传回的html样式 -->
                    <div style="background:rgb(79,145,210);width:140px;margin:20px;position:relative;top:10px" >
                        <li style="color:#fff;text-indent:5px;">句式结构错误</li>
                    </div>
                    <div style="margin:0 10px 0 20px">从句式结构考虑，整句话有累赘错误</div>
                    <div style="margin:0 10px 0 20px;color:rgb(117,117,117);">The <span style="color:rgb(238,188,80);text-decoration:line-through;">Imperial Palace</span> has a long history originated in Dynasty</div>
                    <div style="margin:0 10px 0 20px;color:rgb(79,145,210);">The Imperial Palace has a long history originated in Ming Dynasty</div>
`